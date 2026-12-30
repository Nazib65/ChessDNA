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
The repository contains only documents: PROJECT_PLAN.md, PROGRESS.md, CLAUDE.md, README.md and docs/. No application code exists.

## 4. Objective
Create a repository where one command starts Postgres, Redis and an API, and where every push is tested. Later phases then add features instead of fixing setup. It also locks Python 3.12, which Maia-2 needs in Phase 12.

## 5. Dependencies
- **Previous phases:** none
- **Existing files:** `PROJECT_PLAN.md`, `PROGRESS.md`, `CLAUDE.md`, `README.md` and `docs/`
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
- [ ] **0.9 Add project documents.** `LICENSE` (GPL-3.0 text), `README.md`, `.env.example`, `.gitignore` (must include `/data/`, `/artifacts/` and `.env`), and `.gitattributes`. Keep the leading slashes: a plain `data/` would also hide `ml/data/` and `docs/data/`. `README.md` and `CLAUDE.md` already exist: add the quick start to the first, and the working commands to the second.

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
- `LICENSE`, `.env.example`, `.gitignore`, `.gitattributes`

**Modified files:** `README.md`, `CLAUDE.md`, `PROGRESS.md`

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

## 15. Learning plan for this phase
**Understand first:** containers, images and volumes, lock files, health versus readiness.

**Problems I solve before you show me an answer:**

1. Redis is down but the API process is fine. What should each of the two health endpoints say, and who uses the answer?
2. Someone starts the app without a database address. When should it fail, and what should the message contain?
3. Which files must never reach GitHub, and how would you prove that they do not?

**Code I write (✍️):** none fixed in this phase.

**Offer me these too:** the `/ready` endpoint (0.4), the settings class (0.2).

**You write by default:** everything else, one small piece at a time, unless I say "I'll write this".

## How to work
This is a learning project. I want to understand it and solve the engineering problems myself, with your guidance.
CLAUDE.md describes how we work. Read it first and follow it. If you cannot open it, these are the main points:

1. Read PROGRESS.md, docs/architecture.md, docs/decisions.md, docs/testing.md and the code from earlier phases. If the
   current state differs from the description above, tell me before you continue.
2. Teach before building. Ask what I already know, explain the concepts in section 15 with ChessDNA examples, and have
   me explain the main ones back.
3. Give me the problems in section 15 one at a time, and wait for my idea. This prompt already contains some answers.
   Do not quote them before I have tried. Test my idea with a concrete case that could break it.
4. Build one small piece at a time, usually one to three files, and stop after each. Never build the whole phase at once.
5. I may write any piece myself. Tasks marked ✍️ are always mine. Give me the signature, inputs, outputs and failing
   tests, without the solution, and wait. Then review my code without rewriting it.
6. If I am stuck, give one hint level at a time: a question, the concept, the steps in words, a similar example. Show the
   solution only when I say "show me the solution".
7. After each piece you write, explain what it does, why it is built this way and what would break without it. Then ask me
   to predict a result before we run it.
8. Implement only this phase. Reuse existing components, keep working behavior, and avoid unnecessary abstractions.
9. Never invent results, datasets, APIs or numbers. Look up current documentation when you are unsure.
10. If you have repository access, work directly on a new branch. If you only have chat access, return complete file
    contents with exact paths and the commands to run, one piece at a time.
11. Run all available tests. Report any test you could not run, and why.
12. Close the phase with interview-style questions, one at a time. Write what I missed under "Concepts to repeat" in
    PROGRESS.md. Update the other documents if this phase changed what they describe.
13. Finish with files created and changed, decisions and reasons, how I can verify the work, and remaining limitations.

Start with step 1, then step 2. Do not write code in your first answer.
