# ChessDNA, Phase 0: Repository, Tooling and CI Foundation

## 1. Your role
Senior backend engineer with strong DevOps habits, setting up a small Python project that one student will maintain.

## 2. Project context
ChessDNA is an open-source (GPL-3.0) web app that imports a player's finished Lichess games, finds recurring
mistakes with Stockfish, and coaches the player with an LLM that may only state facts verified by code.
Stack: Python 3.12, FastAPI, SQLAlchemy 2, Alembic, PostgreSQL 17 with pgvector, Redis + RQ, python-chess,
Stockfish 19, Next.js with chessground, Docker Compose, GitHub Actions. Budget: $0. One student developer on
Windows 11 (6-core CPU, 16 GB RAM, RTX 4050 with 6 GB).
Shared rules:
- Product code is in src/chessdna. ml/ and evals/ may import chessdna, and chessdna never imports them.
- API paths start with /api/v1. Errors look like {"error": {"code", "message", "request_id"}}.
- Engine scores are stored from White's point of view. Only win_prob_for() converts them.
- Win probability = 1 / (1 + exp(-0.00368208 * centipawns)). A drop of 0.05 is an inaccuracy, 0.10 a mistake,
  0.15 a blunder.
- Fair play: finished games only. Opponent usernames are never stored.

## 3. Current state
The repository contains only documents: PROJECT_PLAN.md, PROGRESS.md, README.md and docs/. No application code exists.

## 4. Objective
Create a repository where one command starts Postgres, Redis and an API, and where every push is tested. Later phases then add features instead of fixing setup. It also locks Python 3.12, which Maia-2 needs in Phase 12.

## 5. Dependencies
- **Previous phases:** none
- **Existing files:** `PROJECT_PLAN.md`, `PROGRESS.md`, `README.md` and `docs/`
- **Libraries:** fastapi, uvicorn, pydantic-settings, sqlalchemy, psycopg, redis, structlog. Development: pytest, httpx, ruff, mypy
- **External services:** GitHub
- **Environment variables:** `ENVIRONMENT`, `DATABASE_URL`, `REDIS_URL`, `LOG_LEVEL`
- **Tools:** uv (not installed yet), Docker Desktop (installed, start it first), Git

## 6. Implementation requirements
- [ ] **0.1 Install uv and pin Python 3.12.** Install uv with `winget install --id=astral-sh.uv -e`, then create `.python-version` and `pyproject.toml`. Use the `src` layout with package name `chessdna`. Put ML libraries in a separate dependency group named `ml`, so the API image stays small.
- [ ] **0.2 Add settings.** In `src/chessdna/config.py`, create `class Settings(BaseSettings)` with the four environment variables above. Provide `get_settings()` with caching. The program must stop at startup with a clear message if a required variable is missing.
- [ ] **0.3 Add logging.** In `src/chessdna/logging.py`, `configure_logging(level: str) -> None` sets up JSON logs. Middleware in the API creates a `request_id`, adds it to each log line and returns it in the `X-Request-ID` header.
- [ ] **0.4 Create the API.** In `src/chessdna/api/main.py`, `create_app() -> FastAPI`.
  - `GET /api/v1/health` returns `{"status": "ok"}` and touches nothing else.
  - `GET /api/v1/ready` checks Postgres and Redis. It returns 200, or 503 with the name of the failing dependency.
- [ ] **0.5 Define the error format.** In `src/chessdna/api/errors.py`, create `AppError(code, message, status_code)` and handlers that return the shared error shape. Unexpected errors return a generic message and are logged with a stack trace.
- [ ] **0.6 Write the Compose file.** Services: `postgres` (image `pgvector/pgvector:pg17`, named volume), `redis`, `api`. Add health checks, and make `api` wait for both. Bind ports to `127.0.0.1` only.
- [ ] **0.7 Limit Docker memory.** Set WSL memory to 8 GB in `C:\Users\<you>\.wslconfig`, so Docker cannot take all 16 GB. This file is outside the repository, so document it in the README.
- [ ] **0.8 Add CI.** `.github/workflows/ci.yml` runs `ruff check`, `ruff format --check`, `mypy src` and `pytest`, with Postgres and Redis as service containers.
- [ ] **0.9 Add project documents.** `LICENSE` (GPL-3.0 text), `README.md`, `.env.example`, `.gitignore` (must include `/data/`, `/artifacts/` and `.env`), and `CLAUDE.md` with the project conventions from this plan. Keep the leading slashes: a plain `data/` would also hide `ml/data/` and `docs/data/`. `README.md` already exists, so only add the quick start.

## 7. Files
**New files**

- `pyproject.toml`, `uv.lock`, `.python-version` — dependencies and Python version
- `src/chessdna/config.py` — settings
- `src/chessdna/logging.py` — JSON logging
- `src/chessdna/api/main.py` — app factory, health and ready
- `src/chessdna/api/errors.py` — shared error format
- `compose.yaml`, `docker/api.Dockerfile` — local stack
- `.github/workflows/ci.yml` — CI
- `tests/unit/test_config.py`, `tests/integration/test_health.py` — tests
- `LICENSE`, `CLAUDE.md`, `.env.example`, `.gitignore`, `.gitattributes`

**Modified files:** `README.md`, `PROGRESS.md`

**Generated artifacts:** Docker images

## 8. Constraints
- Python 3.12 only. Do not use 3.13 or later.
- The machine runs Windows 11 with PowerShell. Every documented command must work there.
- Do not create database tables, workers or a frontend. Do not add empty placeholder packages for later phases.

## 9. Interfaces and data contracts
- get_settings() -> Settings
- configure_logging(level: str) -> None
- create_app() -> FastAPI
- AppError(code: str, message: str, status_code: int)
- Error body: {"error": {"code": str, "message": str, "request_id": str}}

## 10. Error handling
- A missing setting stops startup with a message that names it.
- /ready reports which dependency failed, but never prints connection strings.

## 11. Tests
- **Unit:** missing `DATABASE_URL` raises an error that names the variable.
- **Integration:** `/ready` returns 200 with both services up.
- **Failure scenario:** stop Redis. `/ready` returns 503 and names `redis`, while `/health` still returns 200.
- **Manual:** open `http://localhost:8000/docs`.
- **Commands:** `uv run pytest`, `docker compose up -d --wait`, `curl http://localhost:8000/api/v1/ready`

Avoid these mistakes:

- Using the installed Python 3.14. Maia-2 will not install on it.
- Committing `.env`. Commit only `.env.example`.
- Writing `data/` instead of `/data/` in `.gitignore`. Git then ignores every folder with that name.
- Using `localhost` inside a container. Services reach each other by name, such as `postgres`.
- Windows line endings breaking shell scripts in Linux containers. Add a `.gitattributes` rule for `*.sh`.

## 12. Expected outputs
A running stack with three healthy containers, two working endpoints, passing tests and a CI workflow.

## 13. Acceptance criteria
- [ ] A fresh clone starts with `docker compose up -d --wait`
- [ ] `uv run python --version` prints 3.12.x
- [ ] `/ready` returns 503 when Redis is stopped
- [ ] CI is green on GitHub
- [ ] `git ls-files` shows no secrets, data or model files
- [ ] `git check-ignore ml/data/x.py` prints nothing, and `git check-ignore data/x` prints the path

## 14. Commands
    uv sync
    uv run ruff check . ; uv run ruff format --check . ; uv run mypy src
    docker compose up -d --wait
    uv run pytest
    curl http://localhost:8000/api/v1/ready

## How to work
1. Inspect the repository before changing anything. Read CLAUDE.md, PROGRESS.md, the section for this phase in
   PROJECT_PLAN.md, docs/architecture.md, docs/decisions.md, docs/testing.md, and the code from earlier phases.
2. If the current state differs from the description above, tell me before you continue.
3. Reuse existing components, preserve working behavior, and follow the existing conventions.
4. Implement only this phase. Do not start later phases or add placeholders for them.
5. Tasks marked with ✍️ are mine. Do not implement them. If mine are not finished, create the function signature and
   failing tests, explain what I need to know, and stop there. If I have finished them, review them and suggest
   improvements without rewriting them.
6. Write clean, modular code without unnecessary abstractions. Add meaningful tests.
7. Never invent results, datasets, APIs or numbers. Look up current documentation when you are unsure.
8. If you have repository access, make the changes directly on a new branch. If you only have chat access, return
   complete file contents with exact paths and the commands to run.
9. Run all available tests. Report any test you could not run, and why.
10. Update PROGRESS.md. Update docs/architecture.md, docs/decisions.md, docs/testing.md and README.md if this phase
    changed what they describe. Put only measured results in them.
11. Finish with: files created and changed, important decisions with reasons, how I can verify the work locally,
    remaining limitations, and three questions that test whether I understood the code.
