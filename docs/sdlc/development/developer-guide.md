# Developer Guide

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start status -->
_Up to date._
<!-- sdlc:auto:end status -->

<!-- sdlc:auto:start source -->
Generated from commit `e73d110` · model `claude-sonnet-5`
<!-- sdlc:auto:end source -->

<!-- sdlc:auto:start overview -->
This repository ('app desgin test') is a Quorq AI SDLC generated project containing two independent applications. The `frontend/` is a Vite + React 19 single-page app representing an approved, reviewed UI design; its screens currently run on seeded sample data rather than live API calls. The `backend/` is a FastAPI 0.115 service that, because no architecture was approved when it was generated, ships only a health check, a stub auth flow (login/me), and the scaffolding (SQLAlchemy models, Alembic migrations, seeding) needed to add real endpoints later. Data persistence uses SQLAlchemy with PostgreSQL in deployment/tests and SQLite as a zero-config local default.
<!-- sdlc:auto:end overview -->

<!-- sdlc:auto:start prerequisites -->
- Node.js (for Vite 6 / React 19 frontend tooling)
- npm
- Python 3.12
- pip
- PostgreSQL 16 (required for backend tests and the approved stack; not required for a bare local run, which defaults to SQLite)
- Docker and Docker Compose (optional, to run the Postgres service in docker-compose.yml)
<!-- sdlc:auto:end prerequisites -->

<!-- sdlc:auto:start setup -->
1. Clone the repository.
2. cd frontend && npm install
3. cd backend && pip install -r requirements.txt
4. (Optional, for Postgres instead of the SQLite default) from the repo root: docker-compose up -d db
5. Copy .env.example to .env and set any values it defines before running either app against real services.
6. Start the backend (uvicorn app.main:app --reload) and, in another terminal, the frontend (npm run dev).
<!-- sdlc:auto:end setup -->

<!-- sdlc:auto:start run -->
| Name | Command | Description |
|---|---|---|
| frontend dev | `npm run dev` | Starts the Vite dev server for the React SPA (run from frontend/). |
| frontend build | `npm run build` | Bundles the frontend for production; does not typecheck. |
| frontend preview | `npm run preview` | Serves the production build locally. |
| backend dev | `uvicorn app.main:app --reload` | Runs the FastAPI service with auto-reload (run from backend/, after pip install). |
| db up | `docker-compose up -d db` | Starts the PostgreSQL 16 container defined in docker-compose.yml (user/db 'app'). |
<!-- sdlc:auto:end run -->

<!-- sdlc:auto:start structure -->
| Path | Purpose |
|---|---|
| `frontend` | Vite + React 19 SPA: the approved, reviewed app design, currently wired to seeded sample data. |
| `frontend/src` | Application source: entry point (main.tsx), API client (api/), shared libs (lib/ui.tsx, lib/icons.tsx, lib/api.ts). |
| `frontend/e2e` | Playwright acceptance tests and support helpers (e.g. admin.ts). |
| `backend` | FastAPI service: currently only a health check and a stub auth flow, plus the ORM/migration/seeding scaffolding for future endpoints. |
| `backend/app` | Application code: main.py (entrypoint/lifespan), database.py (engine/session), models.py, schemas.py, auth.py, seed.py, routers/. |
| `backend/alembic` | Alembic migration environment and versioned migration scripts (alembic/versions). |
| `backend/tests` | Pytest suite: unit/ and integration/ tests (e.g. test_auth.py, test_health.py), plus conftest.py fixtures. |
| `backend/scripts` | Helper scripts: export_openapi.py (generates OpenAPI spec for the frontend) and smoke.py. |
| `.devcontainer` | VS Code devcontainer configuration for a consistent local dev environment. |
| `.quorq` | Platform metadata (handoff.json) used by the Quorq AI SDLC platform. |
<!-- sdlc:auto:end structure -->

<!-- sdlc:auto:start conventions -->
- Backend request/response bodies are Pydantic models inheriting from ApiModel (app/api_model.py), which serializes to camelCase JSON even though Python code uses snake_case.
- One router per architecture component that owns endpoints (backend/app/routers/), included into the main FastAPI app.
- Unimplemented generated routes return a typed StubResponse rather than raising, so the service stays startable and its OpenAPI document is always complete.
- Database schema changes go through Alembic migrations (backend/alembic/versions/), never SQLAlchemy's create_all; the app runs migrations on startup via prepare_database().
- DATABASE_URL defaults to local SQLite for zero-config runs, and is overridden (e.g. to PostgreSQL) for tests and deployments without code changes.
- Frontend API calls go exclusively through the generated client in src/api/client.ts (produced by `npm run gen:api` from the backend's OpenAPI spec), never raw fetch.
- Session auth token is stored in localStorage (frontend/src/lib/api.ts) and sent as a bearer token ahead of the shared project bearer.
- Frontend code style enforced via ESLint (flat config) and Prettier; backend via ruff (ruff.toml).
<!-- sdlc:auto:end conventions -->

<!-- sdlc:auto:start testing -->
| Name | Command | Description |
|---|---|---|
| frontend unit tests | `npm test` | Runs Vitest component tests located beside the components they cover (frontend/src). |
| frontend lint | `npm run lint` | Runs ESLint over the frontend app; this is the gate the platform runs during development. |
| frontend e2e | `npm run test:e2e` | Runs Playwright acceptance tests from frontend/e2e; builds/serves the app locally unless E2E_BASE_URL is set. |
| frontend e2e browser install | `npm run test:e2e:install` | Installs the Chromium browser Playwright needs before running test:e2e. |
| backend tests | `pytest` | Runs backend unit and integration tests (backend/tests); requires PostgreSQL per TESTING.md. |
| backend lint | `ruff check .` | Lints the backend Python code per backend/ruff.toml. |
<!-- sdlc:auto:end testing -->

<!-- sdlc:auto:start troubleshooting -->
| Problem | Solution |
|---|---|
| Backend fails on startup with 'alembic.ini is missing beside app/' | Ensure alembic.ini and the alembic/ directory are present next to backend/app (they are copied into the Docker image); restore them if removed. |
| Frontend cannot reach the backend / CORS errors in the browser | Check that the backend's ALLOWED_ORIGINS includes the frontend origin, or rely on the built-in dev defaults (http://localhost:5173 / 127.0.0.1:5173) when running `npm run dev`. |
| pytest fails or cannot connect to a database | Backend tests expect PostgreSQL (see TESTING.md); start it with `docker-compose up -d db` from the repo root and point DATABASE_URL at it before running pytest. |
| `npm run build` succeeds but `tsc` reports type errors | The build does not typecheck; run `npm run typecheck` separately to catch and fix TypeScript issues in generated screens. |
| Playwright e2e tests fail to launch a browser | Run `npm run test:e2e:install` first to fetch the Chromium binary Playwright needs. |
<!-- sdlc:auto:end troubleshooting -->
