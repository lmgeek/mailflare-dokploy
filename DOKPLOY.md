# Desplegar Mailflare en Dokploy

Proyecto clonado para este despliegue en:

```text
C:/Users/Mando/Documents/Dev/webtool/mailflare
```

No hay una plantilla oficial de Dokploy. Usa la configuración incluida aquí o el `docker-compose.yml` original.

## 1. Crear el servicio

En Dokploy:

1. Crea un **Compose** service, no un **Stack**.
   - **Stack** no soporta `build`; esta configuración construye la imagen desde el repositorio.
   - Si usas **Stack**, elige en su lugar `docker-compose.image.yml`, que usa la imagen publicada en GHCR.
2. Apunta al repositorio/directorio local de este proyecto.
3. Deja la raíz del repositorio como contexto de build.
4. Usa como archivo Compose:

   ```text
   docker-compose.dokploy.yml
   ```

   El archivo original `docker-compose.yml` también sirve, pero requiere que `.env.docker` exista y publica el puerto 25. La variante `docker-compose.dokploy.yml` no requiere `.env.docker` y usa el dominio/red de Dokploy para el tráfico web.
5. No pegues secretos en el archivo Compose. Guárdalos en el entorno de Dokploy. Las variables de `.env` de Dokploy **no se inyectan automáticamente** en el contenedor salvo que Compose las pase con `${VAR}`; esta variante sí hace eso para las variables soportadas. Consulta `.env.dokploy.example`.

## 2. Variables mínimas

Configura:

```dotenv
APP_URL=https://mailflare.tu-dominio.com
TRUST_PROXY=1
PORT=3000
HOST=0.0.0.0
```

`APP_URL` debe ser el origen público exacto, sin ruta final, y normalmente `https://...`. Es necesario para restablecimiento de contraseña, JMAP, passkeys, comprobaciones de mismo origen, read receipts y webhooks. Cambia `APP_URL` si cambia el dominio.

`TRUST_PROXY=1` es correcto porque Dokploy/Traefik actúa como reverse proxy. Solo mantén esta opción si el contenedor no se expone directamente sin un proxy confiable.

## 3. Dominio y WebSocket

En la configuración de dominio de Dokploy:

- servicio: `mailflare`;
- puerto del contenedor: `3000`;
- usa HTTPS;
- permite upgrades de WebSocket, especialmente para `/api/realtime`.

Abrir/publicar el puerto web no es necesario manualmente para el dominio gestionado por Dokploy. No reutilices el puerto web de otro servicio. La variante expone `3000` dentro de la red; no publica `3000` en el host.

La ruta inicial es `https://mailflare.tu-dominio.com/setup`. Crea la cuenta administradora y añade el dominio de correo.

## 4. Persistencia

`/data` contiene la base SQLite, archivos, backups y estado. La configuración incluida crea y monta:

```yaml
volumes:
  mailflare-data:/data
```

No elimines ni recrees `mailflare-data` al redesplegar. Conserva el mismo volumen entre actualizaciones. Si usas una base externa, `DATABASE_URL` no sustituye la persistencia de archivos; sigue montando `/data`.

Haz una copia completa de `/data`, o usa la página Backups, antes de actualizar. Las migraciones se ejecutan al iniciar y solo avanzan; si fallan, el contenedor termina. Para rollback, restaura la copia y vuelve a la versión anterior. Revisa los logs de Dokploy.

## 5. Correo saliente

La app puede arrancar sin proveedor, pero **no enviará correo real**. Configura al menos uno:

- `SMTP_URL`, por ejemplo `smtps://usuario:clave@smtp.example.com:465`;
- Cloudflare Email Sending: `CF_ACCOUNT_ID` y `CF_TOKEN` con permiso Email Sending, con Email Sending activado en la zona;
- `RESEND_API_KEY`;
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` para Amazon SES.

Configura también SPF, DKIM y DMARC para el dominio de envío. No confundas un token de build de Dokploy con un `CF_TOKEN` de runtime para Cloudflare Mailflare.

## 6. Correo entrante

La variante incluida usa `SMTP_INBOUND_PORT=0`, por lo que no abre SMTP inbound. Para recibir correo elige una opción:

### SMTP integrado

1. Publica el puerto `25:25` (la línea está comentada en el Compose).
2. Define `SMTP_INBOUND_PORT=25`.
3. Define `MAIL_HOSTNAME`, por ejemplo `mail.tu-dominio.com`.
4. Abre/publica el puerto 25 TCP en el servidor y en el firewall/seguridad del proveedor cloud. Muchos proveedores bloquean el 25 saliente/entrante.
5. Apunta el MX del dominio a ese host y crea MX, SPF y DMARC; Mailflare muestra los registros concretos al añadir el dominio.
6. Un dominio web gestionado por Dokploy **no sustituye** la configuración SMTP ni abre el puerto 25.

El usuario `node` no puede abrir el puerto 25 directamente dentro del contenedor; el mapeo `25:25` publica `25` en el host y reenvía internamente al contenedor. El original usa esta forma. Si no quieres inbound, mantén `SMTP_INBOUND_PORT=0`.

### Relay de Cloudflare Email Routing

Mantén MX en Cloudflare, despliega `deploy/cloudflare-email-relay`, comparte `INBOUND_WEBHOOK_SECRET` con el Worker, apunta el Worker a `APP_URL/api/inbound`, y mantén `SMTP_INBOUND_PORT=0`. No expongas el puerto 25 en ese caso.

## 7. Opciones adicionales

- Turnstile: `NEXT_PUBLIC_TURNSTILE_SITE_KEY` se lee **en build time** y se pasa como build arg; `TURNSTILE_SECRET_KEY` se define en runtime. Reconstruye tras cambiar la clave pública. La imagen prebuilt no incluye Turnstile.
- `MCP_ENCRYPTION_KEY`: clave de 16+ caracteres para cifrar tokens MCP guardados; mantenla estable y secreta.
- Push: `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`; conserva la clave privada.
- `CF_TOKEN` también puede usarse para gestión DNS/Email Routing con permisos adicionales, independientemente de si el envío usa otro proveedor.
- `DATABASE_URL`/`DATABASE_DRIVER` permiten PostgreSQL, MySQL/MariaDB o libSQL/Turso en lugar de SQLite. Revisa `docs/databases.md`; sigue necesitando `/data` para archivos y backups.
- `BACKUP_RECOVERY_SECRET` y `INBOUND_WEBHOOK_SECRET` deben ser secretos aleatorios largos cuando se usan.

## 8. Notas operativas

- Migraciones al iniciar: backup antes de actualizar y revisa logs si el contenedor no sale de restart.
- **Los jobs viven en memoria y se pierden al reiniciar.** Correo no enviado programado, undo-send, jobs entrantes no procesados y raw files no procesados pueden perderse; el cleanup no procesado elimina raw files después de 24 horas. No reinicies durante envíos críticos.
- Backups internos diarios a las 02:00 UTC en `/data/blobs/backups`, pero haz una copia externa completa del volumen.
- Build verificado previamente en este mismo commit: `docker build ...` terminó correctamente. Esta variante no ha sido probada en una instancia real de Dokploy ni con tu dominio, DNS, SMTP ni credenciales.
