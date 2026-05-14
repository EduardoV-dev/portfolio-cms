# Portfolio CMS

Strapi 5 content backend for portfolio site.

## Overview

- Framework: Strapi 5
- Language: TypeScript
- Default DB in Docker: PostgreSQL 16
- Local fallback DB: SQLite

## Prerequisites

- Node.js `>=22.0.0`
- pnpm `10`
- PostgreSQL instance (optional if using SQLite fallback)

## Setup

1. Install dependencies:

```bash
pnpm install
```

2. Create local environment file:

```bash
cp .env.example .env
```

3. Update DB and secret values in `.env`.

4. Start development server:

```bash
pnpm dev
```

Strapi admin opens at `http://localhost:1337/admin`.

## Environment variables

| Variable | Description |
|---|---|
| `ADMIN_JWT_SECRET` | Secret for Strapi admin panel JWTs |
| `APP_KEYS` | Comma-separated session keys (four values) |
| `API_TOKEN_SALT` | Salt used to generate API tokens |
| `JWT_SECRET` | Secret for content API JWTs |
| `DATABASE_CLIENT` | `postgres` or `sqlite` |
| `DATABASE_HOST` | `127.0.0.1` locally, `postgres` in Docker |
| `DATABASE_PORT` | DB port (`5432`) |
| `DATABASE_NAME` | Database name (`portfolio`) |
| `DATABASE_USERNAME` | DB username (`portfolio`) |
| `DATABASE_PASSWORD` | DB password (`portfolio`) |
| `DATABASE_SSL` | `false` for local or Docker setups |

## Database modes

- `DATABASE_CLIENT=postgres`: use PostgreSQL (recommended for parity).
- `DATABASE_CLIENT=sqlite`: use local SQLite for quick standalone runs.

## Scripts

Run from `portfolio-cms` directory.

| Script | Description |
|---|---|
| `pnpm dev` | Start Strapi with auto-reload |
| `pnpm start` | Start Strapi without auto-reload (production-like) |
| `pnpm build` | Build Strapi admin panel |

## Notes

- This service runs standalone from frontend app.
- Keep `.env` out of version control.
