# Operations

Quick operational reference for The Hive. Full deployment detail lives in [`DEPLOYMENT.md`](https://github.com/SWE-574/SWE-574-3/blob/main/DEPLOYMENT.md) in the repo.

## Stack

| Service | Role | Port |
| --- | --- | --- |
| Daphne (Django + Channels) | Backend API and WebSocket server | 8000 |
| Vite | Frontend dev server (local only) | 5173 |
| Nginx | Reverse proxy in production; serves built frontend, proxies `/api` and `/ws`, fronts MinIO at `/hive-media/` | 80/443 |
| PostgreSQL + PostGIS | Primary database; geospatial queries for service distance | 5432 |
| Redis | Channels layer for WebSockets, cache layer for ranking | 6379 |
| MinIO | S3-compatible object storage for user uploads (avatars, service photos, review media) | 9000 / 9001 |

The backend is launched with `daphne -b 0.0.0.0 -p 8000 hive_project.asgi:application`, never `runserver`. WebSockets are core to the product.

## Environment

The repo uses a single root `.env` symlinked to either `.env.local` or `.env.production`. Generate them with `make env` (interactive). Switch profiles with `make env-local` / `make env-prod`. Inspect with `make env-status`.

## Make targets that matter

| Target | When to use |
| --- | --- |
| `make setup` | First-time setup. Creates the venv, installs deps, brings up infra, runs migrations, installs npm deps. |
| `make setup-demo` | Same as `setup` plus seed data. Demo login: `elif@demo.com` / `demo123`. |
| `make dev` | Daily local stack: infra in Docker, backend and frontend native. Kills anything on 8000/5173 first. |
| `make dev-all` | Same as `dev` plus the Expo mobile server on 8081. |
| `make migrate` | Run Django migrations against the current DB. |
| `make db-time SET="..."` | Shift the DB container clock for testing time-window logic. Always pair with `make db-time-reset` after. |
| `make reset` | Destroys all infra volumes (DB, Redis, MinIO). Use only when you actually want to wipe local data. |

Production uses the `prod-*` set of targets and `docker-compose.prod.yml`.

## Geospatial dependency

PostGIS is required (`django.contrib.gis.db.backends.postgis`). On Apple Silicon the `imresamu/postgis:15-3.4-alpine` image is auto-selected. On macOS Django 5+ no longer probes for GDAL/GEOS by name; install them with `brew install gdal geos` or the backend will fail to start.

## Media

User uploads go to MinIO via `django-storages`. In Docker and prod, Nginx proxies `/hive-media/` to MinIO; in local dev, `MEDIA_URL` points directly at `http://localhost:9000/hive-media/`. The selection happens in `settings.py` based on whether `MINIO_ENDPOINT` resolves to `minio:` (the Docker hostname).

## Throttling in production

`THROTTLE_RELAXED=True` is the production default: throttling stays on but limits are high. `DISABLE_THROTTLING=True` is the DEBUG default. Don't ship with throttling disabled.

## Rolling back

The deploy is a rebuild against a pinned image. Roll back by pinning the previous tag and re-running the prod compose. Database migrations are forward-only; if a migration is bad, the recovery path is a forward fix migration, not a rollback.

## Health

`GET /api/health/` returns 200 when the database and Redis are reachable, 503 otherwise. Use it for the load-balancer health check.
