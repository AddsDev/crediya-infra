# CrediYa -  Orquestación de Microservicios con Docker Compose

Este repositorio orquesta **dos microservicios** (`auth-service`, `loan-service`) y deja preparado un tercero (`report-service`, **pendiente**) bajo un **docker-compose**. 

Cada microservicio sigue **arquitectura hexagonal** con **Scaffold de Bancolombia**, **Java 17**, **Gradle** y **Spring WebFlux**, y usa **PostgreSQL** como base de datos. Las **migraciones** corren con **Flyway** por cada servicio.


## 1. Estructura y convenciones

Cada microservicio tiene esta estructura base (ejemplo `ms-auth` y `ms-loan-applications`):
```
.
├── applications
├── deployment
│   ├── Dockerfile
│   └── docker-compose.yml   # compose de desarrollo local del microservicio (opcional)
├── domain
├── infrastructure
│   └── driven-adapters
│       └── r2dbc-postgresql
│           └── src/main/resources/db/migration   # <— Ruta de migraciones (Flyway)
├── gradle / gradlew / build.gradle / settings.gradle / main.gradle
└── README.md / swagger.yml / etc.
```

**Dockerfile de cada microservicio** se referencia así desde el compose principal:
```yaml
build:
  context: ./[MICROSERVICIO_FOLDER]
  dockerfile: deployment/Dockerfile
```

**Flyway por servicio** monta la ruta de migraciones:

```yml
volumes:
      - ./[MICROSERVICIO_FOLDER]/infrastructure/driven-adapters/r2dbc-postgresql/src/main/resources/db/migration:/flyway/sql:ro
```

## 2. Servicios incluidos en `docker-compose.yml` (main)

- **postgres-auth-db**: PostgreSQL para `auth-service` (imagen `postgres:17-alpine`).
- **flyway-auth**: job de migraciones para `auth-service` (imagen `flyway/flyway:11.11.0`).
- **auth-service**: microservicio de autenticación (Spring Boot, perfil `docker`). Persiste llaves JWK en un volumen (`auth_keys`) dentro de `~/.crediya/keys` del usuario del contenedor.
- **postgres-loan-db**: PostgreSQL para `loan-service` (imagen `postgres:17-alpine`).
- **flyway-loan**: job de migraciones para `loan-service` (imagen `flyway/flyway:11.11.0`).
- **loan-service**: microservicio de gestión de solicitudes (Spring Boot, perfil `docker`).

> **Nota sobre `report-service`**: se deja pendiente, pero seguirá la misma convención (`deployment/Dockerfile`, Flyway propio y variables en `.env`).

## 3. Variables de entorno – `.env.example`
Copia este archivo a `.env` y ajusta valores **solo para entorno local**. No subas `.env` con secretos reales.
```bash
cp .env.example .env
```

### 3.1 AUTH

- `AUTH_POSTGRES_DB` — Nombre de la base de datos de **auth** en el contenedor de Postgres.
- `AUTH_POSTGRES_USER` — Usuario de base de datos para **auth**.
- `AUTH_POSTGRES_PASSWORD` — Password del usuario de base de datos para **auth**.
- `AUTH_PG_HOST_PORT` — Puerto **expuesto en el host** para conectarte desde tu máquina a la DB de **auth** (mapea host:container → `${AUTH_PG_HOST_PORT}:5432`).
- `AUTH_PG_PORT` — Puerto **interno** que usarán los contenedores para conectar a Postgres (normalmente `5432`). Se inyecta a Flyway y al microservicio.
- `AUTH_DB_SCHEMA` — Esquema por defecto (p. ej. `ms_users`) donde aplican las migraciones y opera R2DBC.

- `AUTH_SERVER_PORT` — Puerto donde corre **Spring** **dentro** del contenedor (`server.port`); por convención `8080`.
- `AUTH_HOST_PORT` — Puerto **del host** donde expones `auth-service` (mapea host:container → `${AUTH_HOST_PORT}:8080`).

- `AUTH_APP_JWT_ISSUER` — **Issuer** (emisor) de JWT para `auth-service`. En modo compose, usualmente `http://auth-service:8080` (DNS interno).
- `AUTH_APP_JWT_AUDIENCE` — **Audience** esperado por clientes que verifican tokens. Puede apuntar a `loan-service` u otro recurso.
- `AUTH_APP_JWT_ACCESS_TTL_SECONDS` — TTL del **access token** en segundos (p. ej. `900` = 15 min).
- `AUTH_APP_JWT_REFRESH_TTL_SECONDS` — TTL del **refresh token** en segundos (p. ej. `2592000` ≈ 30 días).
- `AUTH_CORS_ALLOWED_ORIGINS` — Lista separada por comas de orígenes permitidos para CORS (p. ej. `*` en local; **restringir en prod**).

### 3.2 LOAN

- `LOAN_POSTGRES_DB` — Nombre de la base de datos de **loan** en su Postgres.
- `LOAN_POSTGRES_USER` — Usuario de base de datos para **loan**.
- `LOAN_POSTGRES_PASSWORD` — Password del usuario de base de datos para **loan**.
- `LOAN_PG_HOST_PORT` — Puerto **expuesto en el host** para conectarte a la DB de **loan** (mapea host:container → `${LOAN_PG_HOST_PORT}:5432`).
- `LOAN_PG_PORT` — Puerto **interno** usado por contenedores para la DB de **loan** (normalmente `5432`).
- `LOAN_DB_SCHEMA` — Esquema por defecto (p. ej. `ms_applications`) donde aplican las migraciones y opera R2DBC.

- `LOAN_SERVER_PORT` — Puerto donde corre **Spring** **dentro** del contenedor de `loan-service` (`server.port`).
- `LOAN_HOST_PORT` — Puerto **del host** donde expones `loan-service` (mapea host:container → `${LOAN_HOST_PORT}:8080`).

#### Autenticación (consumo de Auth desde Loan)
- `LOAN_APP_JWT_ISSUER` — **Issuer** que `loan-service` usará para **validar** tokens JWT (apunta a `auth-service` dentro de la red de compose, p. ej. `http://auth-service:8080`).
- `LOAN_APP_JWT_AUDIENCE` — **Audience** esperado por `loan-service` al validar JWT (normalmente coincide con el recurso protegido).
- `LOAN_CORS_ALLOWED_ORIGINS` — Orígenes permitidos para CORS en `loan-service` (p. ej. `*` en local; **restringir en prod**).

#### Config de clientes internos de `loan-service`
- `LOAN_EMAIL_VALIDATOR_BASE_URL` — Base URL del validador de email (en local, suele ser `http://auth-service:8080`).
- `LOAN_EMAIL_VALIDATOR_CONNECT_TIMEOUT` — Timeout de conexión (ms).
- `LOAN_EMAIL_VALIDATOR_READ_TIMEOUT` — Timeout de lectura (ms).
- `LOAN_EMAIL_VALIDATOR_DEFAULT_RETRY_ATTEMPTS` — Retries por defecto para el cliente (entero).

## 4. Ejecución
### 4.1 Requisitos

- Docker Engine / Docker Desktop.
- Puertos libres en el host para lo definido en `.env` (por defecto: `8080`, `8081`, `5433`, `5434`).
### 4.2 Pasos
```bash
# 1) Copia el .env de ejemplo
cp .env.example .env

# 2) (Opcional) Ajusta puertos y credenciales locales en .env

# 3) Construye e inicia
docker compose up -d --build

# 4) Verifica estado
docker compose ps

# 5) Sigue logs
docker compose logs -f auth-service
docker compose logs -f loan-service
```

**Boot Flow**:
1. Se inicializan **Postgres** (`postgres-auth-db`, `postgres-loan-db`).
2. Se ejecutan **migraciones Flyway** por servicio (`flyway-auth`, `flyway-loan`) montando la ruta:
   - `./ms-auth/infrastructure/.../db/migration:/flyway/sql:ro`
   - `./ms-loan-applications/infrastructure/.../db/migration:/flyway/sql:ro`
3. Arrancan los **microservicios** con `SPRING_PROFILES_ACTIVE=docker` (asegúrate de tener `application-docker.yml` en cada servicio con propiedades parametrizadas por ENV).

## 5.  Endpoints y conexiones
- **auth-service**: expuesto en `http://localhost:${AUTH_HOST_PORT}` (por defecto `http://localhost:8080`).
  - Emite JWT (`issuer` = `${AUTH_APP_JWT_ISSUER}`).
  - Guarda llaves JWK en volumen `auth_keys` en la ruta del contenedor: `/home/spring/.crediya/keys`.

- **loan-service**: expuesto en `http://localhost:${LOAN_HOST_PORT}` (por defecto `http://localhost:8081`).
  - **Valida** JWT contra `auth-service` usando `LOAN_APP_JWT_ISSUER` y `LOAN_APP_JWT_AUDIENCE`.
  - Usa Postgres interno `postgres-loan-db:5432` y esquema `${LOAN_DB_SCHEMA}`.

- **Postgres (auth)**: opcionalmente accesible desde el host por `${AUTH_PG_HOST_PORT}`.
- **Postgres (loan)**: opcionalmente accesible desde el host por `${LOAN_PG_HOST_PORT}`.
> **Buenas prácticas**: no expongas puertos de DB en ambientes compartidos. Para inspección local, usa `docker exec -it <container> psql`.

## 6. Comandos útiles

```bash
# Reconstruir solo un servicio
docker compose build auth-service && docker compose up -d auth-service

# Conectarte a psql dentro del contenedor de DB de loan
docker exec -it postgres-loan-db psql -U "$LOAN_POSTGRES_USER" -d "$LOAN_POSTGRES_DB"

# Volcar variables efectivas
docker compose config

# Apagar todo y borrar volúmenes (⚠️ borra datos locales)
docker compose down -v
```

## Notas:
 - Pendientes:
 ```
  git submodule add -b develop git@github.com:tu-org/ms-report.git ms-report

  git submodule update --remote --merge
 ```
**Autor:** AddsDev