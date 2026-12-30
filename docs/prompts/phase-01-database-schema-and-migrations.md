# ChessDNA, Phase 1: Database Schema and Migrations

## 1. Your role
Senior database engineer who reviews a student's schema design and turns it into tested migrations.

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
Phase 0 is complete: settings, logging, health endpoints, Compose with Postgres 17 (pgvector image) and Redis, and CI. The student has written docs/adr/0001-schema.sql by hand.

## 4. Objective
Design the seven core tables by hand and put them under version control with Alembic. The schema decides which bugs are impossible: if the database rejects duplicate games, no later code can create them.

## 5. Dependencies
- **Previous phases:** 0
- **Existing files:** `src/chessdna/config.py`, `compose.yaml`
- **Libraries:** sqlalchemy, alembic, psycopg
- **External services:** none
- **Environment variables:** `DATABASE_URL`, `TEST_DATABASE_URL`
- **Tools:** `psql` through `docker compose exec postgres psql -U chessdna`

## 6. Implementation requirements
- [ ] ✍️ **1.1 Write the DDL by hand** in `docs/adr/0001-schema.sql`. Use the column list in Part 1, section 4 and decide types, nullability and constraints yourself. Use these rules:
  - Identity `BIGINT` primary keys, `TIMESTAMPTZ` for all times, `TEXT` with `CHECK` for small sets such as `speed`.
  - `games`: unique (`user_id`, `lichess_game_id`). The same game may belong to two users.
  - `positions`: unique (`game_id`, `ply`). `ply` is the number of half-moves already played, starting at 0. The final position has no move, so `move_uci` is nullable.
  - `engine_evals`: unique (`epd`, `engine_version`, `nodes`, `multipv`). Scores are always from White's point of view. A `CHECK` ensures that exactly one of `cp` and `mate` is set.
  - `analysis_jobs`: unique (`game_id`, `profile`). `status` is `queued`, `running`, `done` or `failed`.
  - `import_jobs`: a partial unique index allows only one active import per user.
  - `mistakes`: unique `position_id`, and a `CHECK` that `win_prob_drop` is between 0 and 1.
- [ ] ✍️ **1.2 Explain each foreign key's delete rule.** Deleting a user must remove their games, positions, jobs and mistakes. It must not remove `engine_evals`, which hold no personal data and are shared.
- [ ] **1.3 Write the SQLAlchemy models** in `src/chessdna/db/models.py` from your DDL, using typed `Mapped[...]` columns. Name every constraint, so migrations stay readable.
- [ ] **1.4 Add sessions** in `src/chessdna/db/session.py`: `get_sync_session()` for workers and `get_async_session()` for the API, both with psycopg 3.
- [ ] ✍️ **1.5 Create the first migration** `migrations/versions/0001_core_tables.py`. Generate it with Alembic, then compare every line with your DDL. Autogeneration can miss `CHECK` constraints.
- [ ] **1.6 Add a synthetic seed command** in `src/chessdna/cli.py`: `seed-synthetic --games 2000` inserts games with random legal moves, about 150,000 positions.
- [ ] ✍️ **1.7 Study three query plans.** Run each query with and without its index, and save the plans with two sentences each in `docs/adr/0001-query-plans.md`:
  1. The newest 20 games of a user
  2. All positions of a game with their evaluations
  3. A user's mistakes by severity

## 7. Files
**New files**

- `docs/adr/0001-schema.sql` — your hand-written design
- `docs/adr/0001-query-plans.md` — query plans and notes
- `src/chessdna/db/base.py` — declarative base and naming rules
- `src/chessdna/db/models.py` — seven models
- `src/chessdna/db/session.py` — sessions
- `src/chessdna/cli.py` — seed command
- `alembic.ini`, `migrations/env.py`, `migrations/versions/0001_core_tables.py`
- `tests/integration/conftest.py` — test database, one rolled-back transaction per test
- `tests/integration/test_schema_constraints.py`, `tests/integration/test_migrations.py`

**Modified files:** `pyproject.toml`, `.env.example`, `.github/workflows/ci.yml`

**Generated artifacts:** none

## 8. Constraints
- Read docs/adr/0001-schema.sql first. Point out problems with reasons and let the student fix them. Do not silently replace the design.
- If that file is missing, stop and ask for it.
- Tests must use real Postgres, never SQLite.
- Create only the seven core tables: users, import_jobs, games, positions, engine_evals, analysis_jobs, mistakes.

## 9. Interfaces and data contracts
- Models: User, ImportJob, Game, Position, EngineEval, AnalysisJob, Mistake
- get_sync_session() -> Iterator[Session]; get_async_session() -> AsyncIterator[AsyncSession]
- CLI: uv run python -m chessdna.cli seed-synthetic --games 2000
- engine_evals scores are White's point of view. positions.ply = half-moves already played.

## 10. Error handling
- Constraint violations surface as IntegrityError with a named constraint.
- The seed command refuses to run when ENVIRONMENT=production.

## 11. Tests
- **Integration, constraints:** inserting the same game twice for one user fails. The same game for two users works. An evaluation with both `cp` and `mate` fails.
- **Integration, deletion:** deleting a user removes games, positions, jobs and mistakes, and keeps `engine_evals`.
- **Integration, migrations:** upgrade, downgrade and upgrade again on an empty database. `alembic check` finds no difference from the models.
- **Edge cases:** a game with zero moves, a second active import for the same user.
- **Manual:** open `psql` and run `\d games`.
- **Commands:** `uv run alembic upgrade head`, `uv run pytest tests/integration`

Avoid these mistakes:

- Trusting autogenerated migrations without reading them.
- Checking for duplicates in Python and then inserting. Two workers can both pass the check. Only a unique constraint is safe.
- Mixing points of view for scores. Store White's view everywhere, and convert in one function.
- Adding indexes "just in case". Each one slows down inserts. Add them for the three queries you measured.
- Testing on SQLite. It treats constraints, JSON and locking differently.

## 12. Expected outputs
Seven tables created by one reversible migration, matching models, constraint tests and a working seed command.

## 13. Acceptance criteria
- [ ] You can draw the seven tables and their relationships from memory
- [ ] Migrations run forward and backward in CI
- [ ] Every unique and check constraint has a test that breaks it
- [ ] Three query plans are saved and explained in your words
- [ ] `alembic check` reports no differences

## 14. Commands
    docker compose up -d --wait postgres
    uv run alembic upgrade head
    uv run alembic check
    uv run pytest tests/integration
    uv run python -m chessdna.cli seed-synthetic --games 2000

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
