Runtime deployment of The Hive using Docker Compose (dev stack). Matches [docker-compose.yml](https://github.com/SWE-574/SWE-574-3/blob/main/docker-compose.yml).

```mermaid
flowchart LR
    subgraph Host["Host (port 80)"]
        Nginx[nginx:alpine]
    end

    subgraph App["Application tier"]
        Frontend[frontend\nVite dev :5173]
        Backend[backend\nDaphne :8000]
    end

    subgraph Infra["Infrastructure tier"]
        DB[(db\nPostGIS 15)]
        Redis[(redis:7-alpine)]
        MinIO[minio\n:9000 / :9001]
    end

    Nginx --> Frontend
    Nginx --> Backend
    Backend --> DB
    Backend --> Redis
    Backend --> MinIO
```

## Service summary

| Service | Image / build | Ports | Purpose |
|---------|----------------|-------|---------|
| **nginx** | nginx:alpine | 80 | Reverse proxy to frontend and backend. |
| **frontend** | Build from ./frontend | 5173 (internal) | React + Vite dev server. |
| **backend** | Build from ./backend | 8000 (internal) | Django + Daphne ASGI (HTTP + WebSocket). |
| **db** | postgis/postgis:15-3.4 | 5432 (internal) | PostgreSQL with PostGIS. |
| **redis** | redis:7-alpine | 6379 (internal) | Cache and Channels layer. |
| **minio** | minio/minio | 9000 (API), 9001 (console) | S3-compatible object storage. |

## Volumes (persistence)

- `postgres_data` - database files  
- `redis_data` - Redis persistence  
- `minio_data` - uploaded objects  
- `media_data` - backend media mount  

---

*Production stack uses [docker-compose.prod.yml](https://github.com/SWE-574/SWE-574-3/blob/main/docker-compose.prod.yml) with production frontend build and HTTPS via Nginx.*
