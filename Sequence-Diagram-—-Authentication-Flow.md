# Sequence Diagram — Authentication Flow

Login, token refresh, and logout. Auth uses JWT in cookies (and optional Bearer header). Aligns with backend [CustomTokenObtainPairView](https://github.com/SWE-574/SWE-574-3/blob/main/backend/api/views.py), refresh, and logout.

```mermaid
sequenceDiagram
    participant U as User
    participant F as Frontend
    participant API as Backend API
    participant DB as Database

    Note over U,DB: Login
    U->>F: Email + password
    F->>API: POST /api/auth/login/
    API->>DB: Validate user, check locked_until
    alt Invalid or locked
        API-->>F: 401 or 423 Locked
        F-->>U: Error message
    else Valid
        API->>API: Issue access + refresh tokens
        API-->>F: Set cookies + user payload
        F-->>U: Redirect / dashboard
    end

    Note over U,DB: Authenticated request
    U->>F: Navigate (cookie sent)
    F->>API: GET /api/... (Cookie: access_token)
    API->>API: Validate JWT
    API-->>F: 200 + data

    Note over U,DB: Token refresh when access expired
    F->>API: POST /api/auth/refresh/ (Cookie: refresh_token)
    API->>API: Validate refresh, issue new access
    API-->>F: Set new access cookie
    F->>API: Retry original request

    Note over U,DB: Logout
    U->>F: Logout
    F->>API: POST /api/auth/logout/
    API->>API: Blacklist refresh token, clear cookies
    API-->>F: 200
    F-->>U: Clear local state, redirect to login
```

## Registration and verification

- **Register:** `POST /api/auth/register/` → create user, send verification email, optional auto-login with tokens.
- **Verify email:** `POST /api/auth/verify-email/` with token from email link → set `is_verified=True`.
- **Password reset:** `POST /api/auth/forgot-password/` → send email; user follows link and submits new password via `POST /api/auth/reset-password/`.
