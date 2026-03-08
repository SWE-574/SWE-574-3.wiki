# Component Diagram — System Architecture

High-level logical architecture of The Hive platform (web).

```mermaid
flowchart TB
    subgraph Client
        Browser[Browser]
        Browser --> SPA[React SPA]
        SPA --> WS[WebSocket Client]
    end

    subgraph Edge
        Nginx[Nginx]
    end

    subgraph Backend
        API[Django REST API]
        ASGI[Daphne ASGI]
        Channels[Django Channels]
        API --> ASGI
        Channels --> ASGI
    end

    subgraph Data
        DB[(PostgreSQL + PostGIS)]
        Redis[(Redis)]
        MinIO[(MinIO / S3)]
    end

    Browser --> Nginx
    Nginx --> SPA
    Nginx --> API
    Nginx --> WS
    WS --> Channels
    API --> DB
    API --> Redis
    API --> MinIO
    Channels --> Redis
```

## Component responsibilities

| Component | Responsibility |
|-----------|----------------|
| **Browser / React SPA** | UI, auth state, API calls, WebSocket for chat and notifications. |
| **Nginx** | Reverse proxy, static assets, WebSocket upgrade to backend. |
| **Django REST API** | REST endpoints, business logic, auth (JWT/cookies), TimeBank, handshakes, forum, admin. |
| **Django Channels** | WebSocket consumers for private chat, public chat, group chat. |
| **PostgreSQL (PostGIS)** | Persistent data: users, services, handshakes, messages, forum, transactions. |
| **Redis** | Cache, session/store for Channels, rate limiting. |
| **MinIO** | Object storage for avatars, service media, uploads. |

---

*See [DEPLOYMENT.md](https://github.com/SWE-574/SWE-574-3/blob/main/DEPLOYMENT.md) in the repo for run and deployment details.*
