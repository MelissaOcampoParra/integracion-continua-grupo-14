# Integración Continua - Grupo 14

[![Build Status](https://app.travis-ci.com/kevin-manzano/integracion-continua-grupo-14.svg?branch=master)](https://app.travis-ci.com/kevin-manzano/integracion-continua-grupo-14)

Proyecto que usa dos contenedores Docker los cuales se comunican entre si:

- **api**: servicio backend en Node.js + Express
- **db**: base de datos PostgreSQL

Ambos contenedores se comunican a través de una red interna de Docker definida en `docker-compose.yml`. La API se conecta a la base de datos usando el nombre del servicio (`db`) como hostname.

## Requisitos

- [Docker](https://www.docker.com/) y Docker Compose (incluido en Docker Desktop)

## Estructura del proyecto

```
.
├── api/                # Código de la API (Node.js + Express)
│   ├── src/
│   ├── Dockerfile
│   └── package.json
├── db/
│   ├── Dockerfile      # Imagen de PostgreSQL con los scripts de init incluidos
│   └── init/           # Scripts SQL que inicializan el esquema y datos de prueba
├── docker-compose.yml
├── .env.example        # Plantilla de variables de entorno
└── .env                # Variables de entorno reales (no se sube al repo)
```

## Cómo levantar el proyecto

1. Clona el repositorio.
2. Copia el archivo de variables de entorno de ejemplo:

   ```bash
   cp .env.example .env
   ```

   Ajusta los valores si lo necesitas (usuario, contraseña, puertos, etc.).

3. Levanta los contenedores:

   ```bash
   docker compose up -d --build
   ```

4. Verifica que ambos contenedores estén corriendo:

   ```bash
   docker compose ps
   ```

## Endpoints disponibles

La API queda expuesta en `http://localhost:3000` (puerto configurable vía `API_PORT` en `.env`).

| Método | Ruta       | Descripción                                   |
|--------|------------|------------------------------------------------|
| GET    | `/`        | Mensaje de bienvenida                           |
| GET    | `/health`  | Verifica que la API y la conexión a la DB estén activas |
| GET    | `/tasks`   | Lista todas las tareas guardadas en la DB       |
| POST   | `/tasks`   | Crea una nueva tarea (body: `{ "title": "..." }`) |

### Ejemplos con curl

```bash
curl http://localhost:3000/health

curl http://localhost:3000/tasks

curl -X POST http://localhost:3000/tasks \
  -H "Content-Type: application/json" \
  -d '{"title": "Nueva tarea"}'
```

## Detener el proyecto

```bash
docker compose down
```

Para eliminar también los datos persistidos de la base de datos:

```bash
docker compose down -v
```

## Integración continua

El proyecto se valida automáticamente con dos herramientas que ejecutan el mismo flujo:
construir las imágenes, levantar el stack, esperar a que `/health` responda, correr la
colección de Postman (`postman/collections/Tasks API`) y bajar los contenedores.

| Herramienta    | Archivo                    | URL de la API en los tests        |
|----------------|----------------------------|-----------------------------------|
| Jenkins        | `Jenkinsfile`              | `http://host.docker.internal:3000` |
| Travis CI      | `.travis.yml`              | `http://localhost:3000` (vía `--env-var baseUrl=...`) |
| GitHub Actions | `.github/workflows/ci.yml` | `http://localhost:3000` (vía `--env-var baseUrl=...`) |

### Jenkins local (Docker)

La carpeta `jenkins/` levanta un Jenkins LTS (JDK 21) ya configurado mediante
Configuration as Code: usuario administrador, credenciales `ci-postgres-*` y el job
`integracion-continua-grupo-14` que ejecuta el `Jenkinsfile` de este repositorio.

```bash
docker compose down            # libera el puerto 3000 y los nombres api/db
cd jenkins
docker compose up -d --build   # http://localhost:8080  (admin / admin123)
```

Luego, en Jenkins: job `integracion-continua-grupo-14` → *Build Now*.

### GitHub Actions (alternativa gratuita a Travis CI y Codeship)

Travis CI exige un plan de pago para ejecutar builds y Codeship fue descontinuado por
CloudBees el 31 de enero de 2026. El workflow `.github/workflows/ci.yml` cubre ambos roles:

- **ci**: mismo flujo del `.travis.yml` (build, stack, `/health`, colección Postman).
- **cd**: en cada push a `master` publica las imágenes `api` y `db` en GitHub Container Registry (`ghcr.io`).

### Configuración de Travis CI

1. Instalar la app de Travis CI en el repositorio de GitHub y habilitarlo en [app.travis-ci.com](https://app.travis-ci.com).
2. En *More options → Settings → Environment Variables* crear (con "Display value in build log" desactivado):
   - `POSTGRES_USER`
   - `POSTGRES_PASSWORD`
   - `POSTGRES_DB`
3. Hacer push a `master` o `entrega-3`: Travis ejecuta el pipeline definido en `.travis.yml`.
