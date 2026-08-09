# Client Onboarding Portal — Go Backend

**Stack:** Go · Fiber v3 · PostgreSQL (pgx) · JWT / Google OAuth2

A client-onboarding platform where prospective clients submit a project brief, get an
automated "readiness" assessment, and go through an admin review workflow before being
approved. The core of this project is a **Go REST API**; it is paired with a Next.js
frontend and an n8n workflow for automated assessment.

## Architecture

```
Next.js client  --->  Go API (Fiber)  --->  PostgreSQL
                            |
                            v
                    n8n webhook (external)
                    AI readiness scoring
```

The Go service owns all business logic, auth, and persistence. The frontend is a thin
client that calls the API. n8n is treated as an external automation service — the
backend POSTs a submission to a webhook and stores whatever readiness assessment comes
back, the same way it might call any third-party API.

## Backend

- **Language / framework:** Go, [Fiber v3](https://gofiber.io/)
- **Database:** PostgreSQL via `pgx`, with embedded SQL migrations (`cmd/migrate`)
- **Auth:** Google OAuth2 login + JWT session cookies, role-based middleware
  (`RequireAuth`, `RequireAdmin`)
- **Layout:** layered architecture — `handlers → services → repositories → models`

```
backend/
  cmd/
    api/        entrypoint — builds config, DB pool, and the Fiber app
    migrate/     standalone migration runner
  internal/
    config/      env-based config loading and validation
    database/    connection pool + embedded migrations
    http/
      handlers/   request handling (auth, submissions, admin submissions)
      middleware/ JWT auth + admin-role guards
      routes/     route registration
    models/      Submission, User
    repositories/ Postgres data access
    services/    AuthService, N8NService
```

### API

| Route                                 | Auth  | Description                                        |
| ------------------------------------- | ----- | -------------------------------------------------- |
| `GET /auth/google`                    | —     | start Google OAuth flow                            |
| `GET /auth/google/callback`           | —     | OAuth callback, issues JWT cookie                  |
| `POST /auth/logout`                   | —     | clear session                                      |
| `GET /auth/me`                        | user  | current user info                                  |
| `POST /submissions`                   | user  | create a submission (triggers n8n readiness check) |
| `GET /submissions`                    | user  | list the current user's submissions                |
| `GET /submissions/:id`                | user  | fetch one of the current user's submissions        |
| `GET /admin/submissions`              | admin | list all submissions                               |
| `PATCH /admin/submissions/:id/status` | admin | approve / reject a submission                      |

### Readiness check flow

1. A user submits a client brief (`POST /submissions`).
2. The backend calls an external **n8n webhook** with the submission data.
3. n8n returns a readiness status, missing items, an AI-generated summary, and a
   recommended next action.
4. The backend persists the submission together with that assessment, and an admin
   later approves or rejects it (`PATCH /admin/submissions/:id/status`).

## Running locally

```bash
# 1. Postgres
docker compose up -d

# 2. Backend
cd backend
# create a .env file with the variables below, then:
go run ./cmd/migrate
go run ./cmd/api

# 3. Frontend (optional, for the full flow)
cd frontend
npm install
npm run dev
```

### Environment variables

Required (server fails to start if these are empty):

| Variable               | Purpose                      |
| ---------------------- | ---------------------------- |
| `DATABASE_URL`         | PostgreSQL connection string |
| `JWT_SECRET`           | signs session JWTs           |
| `GOOGLE_CLIENT_ID`     | Google OAuth client ID       |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret   |
| `GOOGLE_REDIRECT_URL`  | Google OAuth callback URL    |

Optional (sensible defaults in `config.go`):

| Variable               | Default                 | Purpose                          |
| ---------------------- | ----------------------- | -------------------------------- |
| `APP_ENV`              | `development`           | environment name                 |
| `PORT`                 | `8080`                  | API listen port                  |
| `FRONTEND_URL`         | `http://localhost:3000` | used for CORS                    |
| `APP_BASE_URL`         | `http://localhost:8080` | backend's own base URL           |
| `JWT_EXPIRES_IN_HOURS` | `168`                   | session JWT lifetime             |
| `AUTH_COOKIE_NAME`     | `agency_portal_token`   | session cookie name              |
| `COOKIE_DOMAIN`        | _(empty)_               | cookie domain scope              |
| `COOKIE_SECURE`        | `false`                 | `Secure` flag on the cookie      |
| `COOKIE_SAME_SITE`     | `lax`                   | `SameSite` cookie policy         |
| `N8N_WEBHOOK_URL`      | _(empty)_               | n8n webhook for readiness checks |

## Frontend

The `frontend/` directory is a Next.js client that consumes the API above. See
[`frontend/README.md`](./frontend/README.md) for its own (default `create-next-app`)
notes.
