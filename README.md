# Money Project (Frontend + Backend)

Aplicación de gestión financiera compuesta por:
- **Frontend (SPA Angular)** en `frontend/`
- **Backend (Django + DRF + SimpleJWT)** en `backend/`

El repositorio raíz es un **meta-repo** que enlaza ambos sistemas mediante **Git submodules**.

## Repositorio raíz (CRÍTICO)

Este repo no contiene el código de la app; solo registra los **commit SHAs** de:
- `backend/`
- `frontend/`

### Flujo de cambios (submodules)
Al modificar código:
1. Entra al submodule correspondiente (`backend/` o `frontend/`).
2. Realiza cambios, ejecuta tests si aplica, y haz commit/push allí.
3. Regresa al repo raíz para actualizar el puntero al commit nuevo.

### Instrucciones obligatorias
Antes de tocar código en cada parte, lee:
- `backend/AGENTS.md` (convenciones y pasos de inicialización)
- `frontend/AGENTS.md` (convenciones Angular y patrones)

## Arquitectura / API

El backend expone endpoints bajo el prefijo **`/api/`**.
Ejemplos:
- Auth (SimpleJWT):
  - `POST /api/token/`
  - `POST /api/token/refresh/`
  - `POST /api/token/verify/`
- Recursos:
  - `GET/POST /api/accounts/`
  - `GET/POST /api/categories/`
  - `GET/POST /api/currencies/`
  - `GET/POST /api/records/`

El frontend consume la API mediante `API_URL` según el entorno.

## Setup local (recomendado)

### Opción A: Ejecutar backend y frontend por separado

#### 1) Backend (Django)

1. Entra al submodule:
   ```bash
   cd backend
   ```

2. Levanta Postgres para desarrollo:
   ```bash
   docker compose up -d
   ```

3. Instala dependencias con `uv` y prepara el entorno:
   ```bash
   uv sync
   ```

4. Ejecuta migraciones:
   ```bash
   uv run python manage.py migrate
   ```

5. Inicialización obligatoria (datos y superusuario)

   Según `backend/AGENTS.md` (y la lógica de `backend/entrypoint.sh`) debes ejecutar:
   ```bash
   uv run python currencies/generate_currencies.py
   uv run python manage.py loaddata currencies
   uv run python -m money.create_superuser
   ```

   > `money.create_superuser` es idempotente y depende de variables de entorno para:
   > - `DJANGO_SUPERUSER_EMAIL`
   > - `DJANGO_SUPERUSER_PASSWORD`

6. Inicia el servidor de desarrollo:
   ```bash
   uv run python manage.py runserver
   ```

El backend típicamente queda en `http://localhost:8000/` (según configuración).

> **Variables de entorno usadas por el backend**
> 
> En `backend/money/settings.py` se leen (con defaults para desarrollo):
> - `DJANGO_SECRET_KEY`, `DJANGO_DEBUG`, `DJANGO_ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`
> - `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT`
> - `CORS_ALLOWED_ORIGINS` (por defecto incluye `http://localhost:4200`)
>
> Se cargan usando `python-dotenv` desde un `.env` (ver el script de deploy para el enfoque de producción).


#### 2) Frontend (Angular)

1. Entra al submodule:
   ```bash
   cd frontend
   ```

2. Instala dependencias (obligatorio usar `pnpm`):
   ```bash
   pnpm install
   ```

3. Levanta servidor de desarrollo:
   ```bash
   pnpm start
   ```

4. Abre el navegador:
   - `http://localhost:4200/`

> Nota: en `frontend/src/environments/environment.development.ts` el API está configurado a `http://localhost:8000`.


### Opción B: Docker / Deploy (alto nivel)

- El backend tiene `backend/Dockerfile` y `backend/entrypoint.sh`.
- El script `entrypoint.sh` realiza (en orden):
  1. `manage.py migrate`
  2. `currencies/generate_currencies.py` + `loaddata currencies`
  3. `money.create_superuser`
  4. arranque del servidor (Gunicorn)
- En producción se usa NGINX para:
  - servir el frontend estático
  - proxy de `location /api/` hacia Gunicorn

(Para detalles exactos, revisa `backend/AGENTS.md`, `backend/entrypoint.sh` y `backend/config_django_env.sh`).

## Scripts útiles

### Backend
- Tests:
  ```bash
  uv run python manage.py test
  ```

### Frontend
- Build:
  ```bash
  pnpm build
  ```
- Tests:
  ```bash
  pnpm test
  ```

## Documentación
- Backend Swagger/OpenAPI: el proyecto usa `drf-spectacular` y agrupa bajo `/api/` (según `SPECTACULAR_SETTINGS`).
- Admin de Django: `GET /admin/`.

---

> Este proyecto fue diseñado para seguir las convenciones de cada submodule. Por eso, antes de cambios en backend/frontend, lee sus `AGENTS.md`.

