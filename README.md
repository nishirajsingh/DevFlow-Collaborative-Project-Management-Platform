# DevFlow — Collaborative Project Management Platform

A student-built project management SaaS using **React + Node.js + Express + PostgreSQL**.

## Monorepo
- `client/`: React + Vite frontend
- `server/`: Express API using MVC-style modules
- `docs/`: architecture, setup, [environment configuration](docs/ENVIRONMENT.md), [pagination](docs/PAGINATION.md), and contribution guides
- `docker-compose.yml`: local PostgreSQL

## Prerequisites
Node.js 20+, npm 10+, Docker Desktop (recommended).

## Quick start
1. Copy `server/.env.example` to `server/.env` (see [docs/ENVIRONMENT.md](docs/ENVIRONMENT.md) for variable details and production requirements). If using Docker Compose for PostgreSQL, also create a root `.env` from `.env.example` and set secure credentials.
2. Start PostgreSQL: `docker compose up -d postgres`.
3. Install dependencies: `npm install`.
4. Generate Prisma client and migrate: `npm run db:generate && npm run db:migrate`.
5. Start both apps: `npm run dev`.

Frontend: http://localhost:5173  
API: http://localhost:5000/api  
Health: http://localhost:5000/api/health

## Student contribution
Read [CONTRIBUTING.md](CONTRIBUTING.md), choose an open issue, wait for assignment, create a feature branch, and submit a pull request referencing the issue. Do not work on an issue assigned to another student.

## Project status
This repository contains the initial working foundation. Features are intentionally divided into GitHub issues for student implementation.

## Running DevFlow with Docker

DevFlow supports containerized deployment using multi-stage Docker builds for the Express API and React frontend.

### Prerequisites

- Docker Desktop or Docker Engine
- Docker Compose v2
- Git

### Environment setup

Copy the root `.env.example` file to `.env`.

```bash
cp .env.example .env
```

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Configure a secure PostgreSQL password and a JWT secret containing at least 32 characters.

Never commit the `.env` file.

### Build and start

From the repository root:

```bash
docker compose up --build -d
```

### Application URLs

| Service | URL |
|---|---|
| Frontend | http://localhost:8080 |
| Express API | http://localhost:5000 |
| API health | http://localhost:5000/api/health |
| Frontend health | http://localhost:8080/health |
| Proxied API health | http://localhost:8080/api/health |

### Build images individually

```bash
docker build -f server/Dockerfile -t devflow-api .
docker build -f client/Dockerfile -t devflow-frontend .
```

### Database initialization

For local development, configure `server/.env` with the matching PostgreSQL credentials and run:

```bash
npm install
npm run db:generate
npm run db:migrate
```

Docker Compose runs a one-shot `migrate` service that executes `prisma migrate deploy` after PostgreSQL becomes healthy. The API starts only after migration succeeds; the frontend waits for the API health check. Check `docker compose logs migrate` on failure.

**Migration ownership:** PR #130 has been merged and owns the canonical baseline (`server/prisma/migrations/0_init`) and subsequent account-deactivation migration (`20261210052246_add_user_deactivation`). This Docker PR does not introduce a duplicate initial migration. The image builds include the committed migration history, and Compose runs `prisma migrate deploy` before allowing the API to start. Do not deploy from a checkout without the canonical committed migrations.

**Existing databases:** If the original tables already exist but no Prisma migration history was recorded, first verify that the schema matches the canonical baseline, then a maintainer can mark that baseline as applied once with `npx prisma migrate resolve --applied 0_init` (from `server/`). Do not mark an incompatible schema as applied. If a local database already recorded the removed `20261210052822` migration, coordinate a migration-history repair with the maintainer; do not drop data or delete migration records blindly.

On a new database with the canonical migrations committed, `docker compose up --build -d --wait` initializes the schema automatically.

### View service status

```bash
docker compose ps
```

### View logs

```bash
docker compose logs -f
```

### Run validation checks

```bash
docker compose config --quiet
```

Windows PowerShell smoke test:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File scripts/docker-smoke-test.ps1
```

### Stop services

```bash
docker compose down
```

PostgreSQL data is preserved in the named Docker volume.

### Security

- API and frontend containers run as non-root users.
- Multi-stage builds exclude development dependencies from production runtimes.
- Environment files are excluded from Docker build contexts.
- Secrets are supplied at runtime.
- PostgreSQL and the direct API port are bound to localhost.
- Docker health checks monitor service availability.

### Troubleshooting

If a container fails to start, inspect its logs:

```bash
docker compose logs api
docker compose logs migrate
docker compose logs frontend
docker compose logs postgres
```

For port conflicts, change the relevant published port in the environment or Compose configuration.

If dependencies change, regenerate and commit the root package lockfile before rebuilding.

```bash
docker compose build --no-cache
docker compose up -d
```
