# AutoFlash AI

AutoFlash AI is being built as a modular monolith. This repository starts with a secure API foundation for accounts and user-owned learning decks.

## Backend stack

- FastAPI + Pydantic
- PostgreSQL 16
- SQLAlchemy 2.x + Alembic
- Redis 7 (infrastructure/readiness foundation for background jobs and caching)
- JWT bearer access tokens and Argon2 password hashing
- Docker Compose
- pytest + HTTPX

## Quick start

1. Copy `backend/.env.example` to `backend/.env`.
2. Change `JWT_SECRET_KEY` to a long random secret.
3. From the repository root, run:

   ```bash
   docker compose up --build
   ```

   The API container waits for PostgreSQL and Redis health checks, applies Alembic migrations, then starts FastAPI at http://localhost:8000. API docs are at http://localhost:8000/docs.

   In another terminal, start the frontend:

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

   The Vite development server proxies `/health` and `/api` requests to the local API, so the browser does not need cross-origin access. Set `VITE_API_BASE_URL` only when the frontend should call an API at a different origin; that API must allow the frontend's origin via CORS.

## Local development

```bash
cd backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install -e '.[dev]'
uv pip install -r requirements.txt
cp .env.example .env       # Windows: copy .env.example .env
pytest -q
```

For local tests, the suite uses isolated in-memory SQLite; production runs on PostgreSQL. To run migrations against the configured database:

```bash
alembic upgrade head
alembic current
```

## API

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/auth/register` | Create account |
| POST | `/api/v1/auth/login` | Obtain JWT (OAuth2 form: `username` is email) |
| POST | `/api/v1/decks` | Create a deck for the authenticated user |
| GET | `/api/v1/decks/{deck_id}` | Retrieve an owned deck |
| GET | `/health` | Liveness check |
| GET | `/ready` | Redis readiness check |

Example authenticated deck creation:

```bash
curl -X POST http://localhost:8000/api/v1/decks \\
  -H 'Authorization: Bearer YOUR_TOKEN' \\
  -H 'Content-Type: application/json' \\
  -d '{"title":"Biology 101","description":"Cell structure"}'
```

## Security and data boundaries

- Passwords are stored as Argon2 hashes; hashes are never returned by API schemas.
- JWTs identify the authenticated account; clients cannot supply an owner ID when creating a deck.
- Deck lookup filters by both deck ID and authenticated owner ID. A foreign deck ID returns the same 404 response as a missing deck.
- User deletion cascades to owned decks at the database level.
- Never use the development JWT secret in a deployed environment. Add secret management, TLS, rate limiting, refresh-token rotation, and production migration controls before public launch.

The automated suite currently contains seven tests covering registration, duplicate accounts, login failure, authenticated deck creation/retrieval, unauthenticated access, cross-account isolation, and Alembic upgrade/downgrade behavior.

## Migration workflow

Migrations are committed source code. The API container runs `alembic upgrade head` before serving requests. Generate future revisions with `alembic revision --autogenerate -m "describe change"`, inspect the generated migration, and commit it with the model change. Do not use `Base.metadata.create_all()` in production.

## Product boundary

This foundation keeps decks independent of uploaded source documents. When ingestion is added, source-file retention should follow the user's explicit retain/delete choice; extracted text and temporary processing data should be deleted after generation, while approved learning materials remain until the user deletes them. Account deletion should remove associated personal data subject to applicable legal and backup-retention requirements.
