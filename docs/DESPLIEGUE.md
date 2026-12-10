# Despliegue — ParkLink Back-End

Este documento describe **dónde y cómo corre la API** en `staging` y
`production`, según el despliegue manual que hoy se ejecuta en la instancia
EC2 y la automatización que lo dispara desde GitHub Actions.

Fuentes: [`.github/workflows/deploy.yml`](../.github/workflows/deploy.yml),
[`.github/workflows/03-scheduled-migrations.yml`](../.github/workflows/03-scheduled-migrations.yml),
[`gunicorn.conf.py`](../gunicorn.conf.py),
[`app/config/settings.py`](../app/config/settings.py),
[`docker-compose.yml`](../docker-compose.yml) y
[`Dockerfile`](../Dockerfile).

---

## 1. Diagrama de despliegue

> Versión en imagen para informes: [`despliegue.png`](despliegue.png).

```mermaid
flowchart TB
    subgraph CLIENTES["Clientes «device»"]
        direction LR
        MOVIL["App móvil Flutter"]
        PANEL["Panel web Administrador"]
        CONSOLA["Consola Vigilante"]
    end

    subgraph GH["GitHub «node»"]
        direction TB
        REPO["Repositorio parklink-backend_Yate<br/>ramas: develop · main"]
        ENVS["Environments + Secrets<br/>staging · production"]

        subgraph CI["GitHub Actions «execution environment»"]
            direction TB
            TEST["Job test<br/>MySQL 8.4 + pytest"]
            DEPLOYJOB["Job deploy<br/>SSH a la EC2"]
            MIGJOB["Workflow de migraciones<br/>cron dominical / manual"]
        end
    end

    subgraph EC2["AWS EC2 — Ubuntu «node»"]
        direction TB
        SSHD["sshd"]
        SCRIPT["/home/ubuntu/deploy.sh «artifact»<br/>(script manual, fuera del repo)"]

        subgraph FLASKAPP["/opt/flaskapp «execution environment»"]
            direction TB
            CODE["app/ «artifact»<br/>código Flask + blueprints"]
            VENV["venv/ «artifact»<br/>Python + requirements.txt"]
            DOTENV[".env «artifact»<br/>DATABASE_URL · SECRET_KEY<br/>JWT_SECRET_KEY · CORS_ORIGINS"]
            UNIT["miapi.service «artifact»<br/>unidad systemd"]
            GUNICORN["Gunicorn «artifact»<br/>gthread · 3 workers<br/>127.0.0.1:8000"]
            BACKUPS[("backups/ «artifact»<br/>*.sql.gz")]
        end

        PROXY["Proxy inverso + TLS<br/>Nginx/Caddy<br/>(configuración fuera del repo)"]
    end

    subgraph EXTERNOS["Servicios externos «node»"]
        MYSQL[("MySQL 8.x<br/>DATABASE_URL")]
        S3[("Amazon S3<br/>bucket de backups")]
        SMTP["SMTP Gmail<br/>Flask-Mailman"]
        SLACK["Slack<br/>webhook"]
    end

    MOVIL -->|"HTTPS/JSON + WSS"| PROXY
    PANEL -->|"HTTPS/JSON + WSS"| PROXY
    CONSOLA -->|"HTTPS/JSON + WSS"| PROXY
    PROXY --> GUNICORN
    GUNICORN --> CODE
    GUNICORN --> VENV
    GUNICORN --> DOTENV
    GUNICORN -->|"SQLAlchemy / PyMySQL"| MYSQL
    GUNICORN -->|"correos"| SMTP

    REPO -->|"push a develop / main"| TEST
    TEST --> DEPLOYJOB
    ENVS -.->|"secretos SSH y app"| DEPLOYJOB
    ENVS -.->|"secretos SSH y app"| MIGJOB

    DEPLOYJOB -->|"SSH"| SSHD
    MIGJOB -->|"SSH"| SSHD
    SSHD --> SCRIPT

    SCRIPT -->|"git reset --hard origin/rama"| CODE
    SCRIPT -->|"pip install -r requirements.txt"| VENV
    SCRIPT -->|"flask db upgrade"| MYSQL
    SCRIPT -->|"systemctl restart miapi"| UNIT
    UNIT --> GUNICORN

    MIGJOB -->|"mysqldump / restore"| BACKUPS
    BACKUPS -.->|"aws s3 cp"| S3
    MIGJOB -.->|"resultado del job"| SLACK
```

---

## 2. Nodos y artefactos

| Nodo | Tipo | Detalle |
|---|---|---|
| App Flutter / Panel web / Consola | `«device»` | Clientes que consumen la API REST (JSON) y WebSockets (`/socket.io`) |
| GitHub | `«node»` | Repositorio, ramas `develop`/`main` y Environments `staging`/`production` con sus secrets |
| GitHub Actions | `«execution environment»` | Runner `ubuntu-latest`; job de pruebas, job de despliegue y workflow de migraciones |
| AWS EC2 | `«node»` | Instancia Ubuntu con `sshd`; recibe el despliegue por SSH |
| `/home/ubuntu/deploy.sh` | `«artifact»` | Script manual que recibe la rama (`develop` o `main`) y ejecuta el despliegue |
| `/opt/flaskapp/app` | `«artifact»` | Checkout del repositorio (`git reset --hard origin/<rama>`) |
| `/opt/flaskapp/venv` | `«artifact»` | Entorno virtual con las dependencias de `requirements.txt` |
| `/opt/flaskapp/.env` | `«artifact»` | Variables de entorno de la app (permisos restringidos) |
| `miapi.service` | `«artifact»` | Unidad systemd que mantiene la API arriba |
| Gunicorn | `«artifact»` | Servidor WSGI de producción: `gthread`, 3 workers, `127.0.0.1:8000` |
| MySQL 8.x | `«node»` | Base de datos apuntada por `DATABASE_URL` |
| `/opt/flaskapp/backups` | `«artifact»` | Respaldos `mysqldump` comprimidos antes de cada migración |
| Amazon S3 | `«node»` | Copia externa opcional de los respaldos (`BACKUP_S3_BUCKET`) |
| SMTP Gmail | `«node»` | Envío de correos desde Flask-Mailman |
| Slack | `«node»` | Notificación del resultado de las migraciones |

### Mapeo de ramas a entornos

| Rama | GitHub Environment | Destino |
|---|---|---|
| `develop` | `staging` | EC2 de staging |
| `main` | `production` | EC2 de producción |

---

## 3. Flujo de despliegue (CI/CD)

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Desarrollador
    participant GH as GitHub
    participant CI as GitHub Actions
    participant EC2 as EC2 (sshd)
    participant SH as deploy.sh
    participant DB as MySQL
    participant APP as miapi.service

    Dev->>GH: push a develop / main
    GH->>CI: dispara deploy.yml
    CI->>CI: job test (MySQL 8.4 + pytest)
    Note over CI: Si las pruebas fallan,<br/>no se despliega
    CI->>EC2: SSH con EC2_SSH_KEY
    EC2->>SH: bash deploy.sh <rama>
    SH->>SH: git fetch + reset --hard origin/<rama>
    SH->>SH: pip install -r requirements.txt (venv)
    SH->>DB: flask db upgrade
    SH->>APP: systemctl restart miapi
    SH->>APP: GET http://127.0.0.1:8000/health
    APP-->>CI: 200 OK
```

Si el health check no responde, el job termina en rojo y el despliegue se
considera fallido.

---

## 4. Flujo de migraciones y respaldo

El workflow `03 - Scheduled Migrations` corre **todos los domingos a las
03:00 (Bogotá)** o de forma manual desde Actions, y sigue la estrategia
expand/contract:

1. Compara la revisión actual de Alembic con `head` y detecta operaciones
   destructivas (`EXPAND` vs. `CONTRACT`). Sin `allow_contract`, aborta.
2. Si hay pendientes y no es `dry_run`, detiene `miapi.service` (mantenimiento).
3. Genera un respaldo `mysqldump | gzip` en `/opt/flaskapp/backups` y lo valida
   (`gzip -t` y la marca `Dump completed`). Si `BACKUP_S3_BUCKET` está
   configurado, lo sube a S3.
4. Ejecuta `flask db upgrade <target>`.
5. Arranca `miapi.service` y hace health check con reintentos.
6. Si algo falla, **restaura el respaldo** y vuelve a levantar la app.
7. Borra respaldos con más de 30 días y notifica a Slack.

---

## 5. Variables de entorno del servidor

| Variable | Uso |
|---|---|
| `APP_PORT` | Puerto público mapeado al contenedor (variante Docker); por defecto `5000` |
| `DATABASE_URL` | URI de MySQL; tiene prioridad sobre las variables `MYSQL_*` |
| `SECRET_KEY` | Firma de sesiones y utilidades de Flask |
| `JWT_SECRET_KEY` | Firma de los tokens JWT |
| `CORS_ORIGINS` | Orígenes permitidos para REST y WebSockets (dominios del front-end) |
| `FLASK_DEBUG` | `0` en staging/producción |
| `MAIL_SERVER`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD` | SMTP de Gmail para correos |
| `ADMIN_EMAILS`, `EMAIL_VIGILANTE_DOMINIO` | Asignación automática de roles por correo |

---

## 6. Despliegue manual en la EC2

El job de despliegue no copia archivos: entra por SSH y delega en
`/home/ubuntu/deploy.sh`, que ejecuta estos pasos dentro de la instancia:

```bash
cd /opt/flaskapp/app
git fetch --prune origin
git reset --hard "origin/${RAMA}"        # develop -> staging, main -> production
git clean -fd

/opt/flaskapp/venv/bin/pip install -r requirements.txt

set -a; source /opt/flaskapp/.env; set +a
/opt/flaskapp/venv/bin/flask db upgrade

sudo systemctl restart miapi
curl -fsS http://127.0.0.1:8000/health   # verificación
```

> **Nota:** `deploy.sh` no está versionado en el repositorio; vive únicamente
> en la EC2. Conviene moverlo al repo (por ejemplo, `scripts/deploy.sh`) para
> que el despliegue sea reproducible.

---

## 7. Variante Docker

El repositorio también incluye una ruta de empaquetado con Docker:

- `Dockerfile`: `python:3.11-slim`, usuario sin privilegios `appuser`,
  `gunicorn` con worker `gthread` en el puerto `5000` y healthcheck a `/health`.
- `docker-compose.yml`: servicio `web`, imagen `parklink-backend:latest`,
  variables desde `.env`, puerto `${APP_PORT:-5000}:5000` y `restart:
  unless-stopped`.

```bash
docker compose up -d --build
```

Esta ruta **no es la que usa hoy el despliegue manual**: el workflow de
migraciones administra `miapi.service` y el `venv` de `/opt/flaskapp`, lo que
confirma que la app corre con **systemd + Gunicorn**, no dentro de un
contenedor. Docker queda como alternativa de empaquetado.

---

## 8. Supuestos

- El **proxy inverso con TLS** (Nginx/Caddy) no está versionado en el repo; el
  diagrama lo muestra como la entrada HTTPS hacia Gunicorn. Gunicorn escucha
  en `127.0.0.1:8000` (ver `gunicorn.conf.py`).
- `DATABASE_URL` puede apuntar a un MySQL gestionado (Aiven, RDS, PlanetScale)
  o a un MySQL en la misma infraestructura; el diagrama lo representa como
  servicio externo.
- La copia a S3 es opcional: si `BACKUP_S3_BUCKET` no está definido, el
  respaldo solo queda en la EC2.
