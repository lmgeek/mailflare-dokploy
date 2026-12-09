# Desplegar Mailflare en Dokploy (nullhorizon.site)

Configuración preparada para este despliegue:

- **Dominio web:** `https://nullhorizon.site` (solo el apex, sin `www`).
- **Correo entrante:** desactivado en el contenedor (`SMTP_INBOUND_PORT=0`). Se puede activar después.
- **Datos:** SQLite y archivos en el volumen Docker `mailflare-data` montado en `/data`.
- **Imagen:** se construye en el servidor desde el `Dockerfile` del repositorio.

Archivos implicados:

| Archivo | Para qué |
| --- | --- |
| `docker-compose.dokploy.yml` | Servicio Compose que Dokploy construye y ejecuta. |
| `.env.dokploy` | Valores listos para pegar en Dokploy. **No se versiona** (contiene secretos). |
| `.env.dokploy.example` | Plantilla versionada, con secretos como marcadores. |
| `Dockerfile` | Build multi-stage (Node 22, Next.js standalone + SMTP + jobs). |
| `DOKPLOY.md` | Este documento. |

> No uses `docker-compose.yml` en Dokploy: publica los puertos `3000` y `25` en el host y exige `.env.docker`. La variante `.dokploy` no publica puertos; Dokploy/Traefik enruta a `mailflare:3000`.

## 1. Requisitos del servidor

- Dokploy instalado y accesible por HTTPS (panel).
- Puertos **80** y **443** abiertos en el firewall del proveedor y del sistema.
- **2 vCPU y 2 GB de RAM mínimo** para el build de Next.js; con 2 GB añade 2 GB de swap. 20 GB de disco.
- El puerto **25 no hace falta** con esta configuración.
- El repositorio `https://github.com/lmgeek/mailflare-dokploy`, rama `main`, accesible desde Dokploy (si es privado, conecta la GitHub App en Dokploy).

## 2. DNS: antes de crear el dominio en Dokploy

Crea estos registros en el proveedor DNS de `nullhorizon.site`. Sustituye `TU_IP` por la IPv4 pública del servidor:

| Tipo | Nombre | Valor | TTL | Obligatorio |
| --- | --- | --- | --- | --- |
| `A` | `@` (`nullhorizon.site`) | `TU_IP` | 300 | Sí |
| `AAAA` | `@` | IPv6 del servidor | 300 | Solo si el servidor tiene IPv6 pública |
| `CAA` | `@` | `0 issue "letsencrypt.org"` | 3600 | Recomendado (permite emitir a Let's Encrypt) |

Comprueba la propagación **antes** de añadir el dominio en Dokploy; si Let's Encrypt no puede resolver el dominio, la emisión del certificado falla:

```bash
nslookup nullhorizon.site 1.1.1.1
dig +short nullhorizon.site A
```

No crees `www.nullhorizon.site`: la app compara el origen con `APP_URL`, así que los formularios y passkeys desde `www` fallarían. Si más adelante lo quieres, añade otro dominio en Dokploy y redirige desde el proxy, o cambia `APP_URL` al host canónico.

Los registros de correo (MX, SPF, DKIM, DMARC) **no van aquí todavía**: se crean al añadir el dominio dentro de Mailflare (paso 7) o al activar el correo entrante (paso 9).

## 3. Crear el servicio en Dokploy

1. **Create Project** → nombre, por ejemplo `mailflare`.
2. **Create Service** → **Docker Compose** (no uses *Stack*: no soporta `build`).
3. Pestaña **General**:
   - **Provider:** GitHub → repositorio `lmgeek/mailflare-dokploy`, rama `main`.
   - **Compose Path:** `./docker-compose.dokploy.yml`.
   - Deja la raíz del repositorio como contexto de build.
4. No definas `container_name` ni puertos de host: Dokploy añade el servicio a `dokploy-network` y enruta por etiquetas.

## 4. Variables de entorno

En la pestaña **Environment** del servicio, pega el contenido de `.env.dokploy` (está en la raíz del proyecto en tu equipo, fuera de Git). Si prefieres hacerlo a mano, parte de `.env.dokploy.example` y rellena los marcadores.

Mínimo imprescindible:

```dotenv
APP_URL=https://nullhorizon.site
TRUST_PROXY=1
```

Notas:

- `APP_URL` debe ser **exactamente** el origen público, sin barra final. Se usa en enlaces de restablecimiento, JMAP, passkeys, webhooks y comprobaciones de mismo origen. Si cambia el dominio, cámbialo aquí y redespliega.
- `TRUST_PROXY=1` es correcto porque Dokploy/Traefik termina TLS delante del contenedor (IP real para los límites de login).
- `SMTP_INBOUND_PORT=0` mantiene apagado el listener SMTP.
- `MCP_ENCRYPTION_KEY`, `INBOUND_WEBHOOK_SECRET` y `BACKUP_RECOVERY_SECRET` ya vienen generados en `.env.dokploy`. No cambies `MCP_ENCRYPTION_KEY` después de guardar tokens MCP: dejarían de descifrarse.
- Las claves VAPID ya están generadas para push. Conserva `VAPID_PRIVATE_KEY`.
- No pegues secretos en `docker-compose.dokploy.yml` ni los subas al repositorio.

Dokploy escribe esa pestaña en un `.env` junto al Compose, y el archivo interpola `${VARIABLE}`. Si falta `APP_URL`, el despliegue falla a propósito con un mensaje claro.

## 5. Dominio en Dokploy

Pestaña **Domains** → **Add Domain**:

| Campo | Valor |
| --- | --- |
| Host | `nullhorizon.site` |
| Service Name | `mailflare` |
| Container Port | `3000` |
| Path | `/` |
| HTTPS | Activado |
| Certificate Provider | **Let's Encrypt** |

- No publiques el puerto `3000` en el host: el Compose ya lo expone solo dentro de la red y Traefik lo alcanza por `dokploy-network`.
- Tras **cualquier** cambio de dominio hay que **redesplegar** (Dokploy inyecta las etiquetas de Traefik al desplegar).
- Puedes usar **Preview Compose** para confirmar que aparecen las etiquetas `traefik.http.routers...` y la red `dokploy-network`.

## 6. Desplegar y verificar

1. Pulsa **Deploy** y espera a que termine el build (la primera vez tarda varios minutos).
2. Revisa los logs: las migraciones se ejecutan al arrancar; si una falla, el contenedor termina y hay que restaurar una copia.
3. Da a Traefik unos segundos para emitir el certificado y comprueba:

```bash
curl -I https://nullhorizon.site
curl -s https://nullhorizon.site/api/setup/status
```

- La primera petición debe devolver una redirección a `/setup` o `200`.
- `api/setup/status` es el mismo endpoint del healthcheck del contenedor.
- El certificado debe ser válido en el navegador (candado).
- Las actualizaciones en tiempo real usan `/api/realtime` por WebSocket; Traefik las reenvía sin configuración extra. Si ves el aviso de reconexión, revisa que el dominio sea el correcto en `APP_URL`.

Si el contenedor está sano pero el dominio da **502**, casi siempre es el puerto del dominio (debe ser `3000`) o que el despliegue no se relanzó después de añadir el dominio.

## 7. Primer arranque

1. Abre `https://nullhorizon.site/setup` y crea la cuenta administradora.
2. Dentro de la app, añade tu dominio de correo y sigue los registros DNS que muestra (MX, SPF, DKIM, DMARC).
3. Para **enviar** correo real configura al menos un proveedor de salida (paso 9). Sin él la app arranca y funciona, pero no envía.

## 8. Persistencia, actualizaciones y backups

- El volumen `mailflare-data` (en `/data`) contiene SQLite, archivos, backups y estado. **No lo borres ni lo recrees** al redesplegar.
- Migraciones al iniciar: solo avanzan. Haz una copia del volumen o descarga un backup desde la página **Backups** antes de cada actualización.
- Para actualizar: haz push a `main` y pulsa **Redeploy** (o vuelve a desplegar el mismo commit).
- Para revertir: despliega el commit anterior **y** restaura la copia del volumen.
- Los jobs viven en memoria: un reinicio pierde envíos programados y trabajos en curso. No redespliegues durante envíos críticos.
- Backups internos diarios a las 02:00 UTC en `/data/blobs/backups`; aun así, guarda una copia externa del volumen.

## 9. Correo (opcional, después)

### Saliente

Configura **uno** en la pestaña Environment y redespliega:

- `SMTP_URL=smtps://usuario:clave@smtp.example.com:465` (cualquier relay SMTP), o
- `CF_ACCOUNT_ID` + `CF_TOKEN` (Cloudflare Email Sending), o
- `RESEND_API_KEY`, o
- `AWS_ACCESS_KEY_ID` + `AWS_SECRET_ACCESS_KEY` + `AWS_REGION` (Amazon SES).

Completa SPF, DKIM y DMARC del dominio de envío; la app muestra los valores al añadir el dominio.

### Entrante en este servidor (SMTP integrado)

Solo si más adelante quieres recibir correo directamente aquí:

1. En `docker-compose.dokploy.yml`, descomenta el bloque `ports: - "25:25"`.
2. Define `SMTP_INBOUND_PORT=25` y `MAIL_HOSTNAME=mail.nullhorizon.site`.
3. Redespliega y abre el puerto **25 TCP** en firewall y proveedor cloud (muchos lo bloquean).
4. DNS: `A mail.nullhorizon.site → TU_IP` y `MX nullhorizon.site → 10 mail.nullhorizon.site`.
5. Añade SPF y DMARC según lo que muestre la app.

Alternativa sin abrir el 25: relay de Cloudflare Email Routing (`deploy/cloudflare-email-relay`), compartiendo `INBOUND_WEBHOOK_SECRET` y apuntando el Worker a `https://nullhorizon.site/api/inbound`.

## 10. Problemas comunes

| Síntoma | Causa | Solución |
| --- | --- | --- |
| Certificado no emitido | El DNS A aún no resuelve o se añadió el dominio antes | Verifica el A, espera la propagación y redespliega el dominio |
| 502 Bad Gateway | Puerto del dominio incorrecto o sin redesplegar | Dominio en `3000`, servicio `mailflare`, redespliega |
| 404 al entrar | Etiquetas de Traefik no aplicadas | Redespliega y revisa **Preview Compose** |
| El contenedor reinicia en bucle | Migración fallida o `APP_URL` ausente | Revisa logs; configura `APP_URL`; restaura backup si hace falta |
| Todos comparten el límite de login | IP del proxy | `TRUST_PROXY=1` |
| No se envía correo | Sin proveedor de salida | Configura `SMTP_URL`, Resend, SES o Cloudflare |
| Error 431 en webhooks | Cabeceras grandes | `MAX_HTTP_HEADER_SIZE=65536` (por defecto) |
| Los formularios fallan desde `www` | Origen distinto de `APP_URL` | Usa `https://nullhorizon.site` (sin `www`) |
| Push no funciona | Sin VAPID o sin HTTPS | Claves VAPID y certificado válido |

## 11. Checklist

- [ ] Registro `A nullhorizon.site → TU_IP` propagado.
- [ ] Servicio **Compose** con `./docker-compose.dokploy.yml` y rama `main`.
- [ ] Environment con `APP_URL=https://nullhorizon.site`, `TRUST_PROXY=1` y los secretos de `.env.dokploy`.
- [ ] Dominio `nullhorizon.site` → servicio `mailflare`, puerto `3000`, HTTPS + Let's Encrypt.
- [ ] Redesplegado después de añadir el dominio.
- [ ] `https://nullhorizon.site/api/setup/status` responde y el certificado es válido.
- [ ] Cuenta administradora creada en `/setup`.
- [ ] Copia externa del volumen `mailflare-data` programada.
