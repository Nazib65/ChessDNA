# ChessDNA, Phase 3: Stockfish Analysis Workers

## 1. Your role
Senior backend engineer with experience in reliable job processing and process management.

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
Phases 0 to 2 are complete: imported games and positions in Postgres, RQ queues (imports, analysis, interactive), a worker container, and endpoints for imports and games. The analysis_jobs, engine_evals and mistakes tables exist but are empty.

## 4. Objective
Analyze imported games in the background and mark the user's mistakes. This phase must survive crashes, duplicate jobs and restarts, because every later feature relies on these evaluations. It is also your best backend interview story.

## 5. Dependencies
- **Previous phases:** 1, 2
- **Existing files:** `db/models.py`, `jobs/queues.py`, `jobs/worker.py`, `ingest/importer.py`
- **Libraries:** chess (already installed)
- **External services:** none
- **Environment variables:** `STOCKFISH_PATH`, `ANALYSIS_WORKERS` (default 5), `ANALYSIS_STALE_MINUTES` (default 15)
- **Tools:** Stockfish 19, downloaded in the Docker build with a checked SHA-256

## 6. Implementation requirements
Analysis runs in its own `worker-analysis` container, separate from `worker-imports`.

- [ ] **3.1 Write the score math** in `src/chessdna/engine/scoring.py`.
  - `win_prob_white(cp, mate) -> float` uses `1 / (1 + exp(-0.00368208 * cp))` with `cp` limited to ±1000. A mate for White is 1.0, against White 0.0.
  - `win_prob_for(side, cp, mate) -> float` is the only place where the point of view changes.
  - `classify_drop(drop) -> Severity | None` uses 0.05, 0.10 and 0.15.
- [ ] **3.2 Wrap the engine** in `src/chessdna/engine/stockfish.py`. `class StockfishEngine` is a context manager with `analyse(board, profile: AnalysisProfile) -> EngineResult`.
  - Limit by nodes, not time, so results do not depend on machine load.
  - Clear the hash between games.
  - `EngineResult` has `cp`, `mate`, `best_move_uci`, `depth` and `lines` (each with score and up to 10 moves).
- [ ] ✍️ **3.3 Write the claim query** in `src/chessdna/engine/analysis.py`: `claim_job(session, job_id) -> AnalysisJob | None`. In one SQL statement, move the job from `queued` to `running`, or take over a `running` job whose `locked_at` is too old. Increase `attempts`. If no row returns, another worker owns it, so exit quietly.
- [ ] **3.4 Analyze a game:** `analyse_game(job_id: int) -> None`.
  1. Claim the job and commit.
  2. Load all positions. Look up which `epd` values already have an evaluation for this profile.
  3. Evaluate only the missing ones. Insert each with `ON CONFLICT DO NOTHING`, and commit every 10 positions so a crash loses little.
  4. Skip the engine for checkmate, stalemate and insufficient material. Set those values directly.
  5. In one transaction, delete and rewrite the game's `mistakes` and set the job to `done`.
- [ ] **3.5 Detect mistakes.** For each user move, `drop = win_prob_for(user, position at ply) - win_prob_for(user, position at ply + 1)`. Save a row if `drop >= 0.05`. If the user played the engine's best move, never save one, since small negative noise is normal.
- [ ] **3.6 Queue analysis after import.** Create `analysis_jobs` rows in the same transaction as the game, then enqueue after the commit. Store only the job ID in Redis.
- [ ] **3.7 Add recovery.** `uv run python -m chessdna.cli requeue-analysis` finds jobs that are `queued` or stale in Postgres and enqueues them again. This also repairs a lost Redis.
- [ ] **3.8 Add the endpoints.** `POST /games/{id}/analysis` returns 202, or 200 if already done. `GET /games/{id}/analysis` returns status, evaluations by ply and mistakes.
- [ ] **3.9 Measure throughput** with `chessdna.cli bench-analysis --games 10` for 1, 3, 5 and 6 workers. Save the table to `docs/results/engine-throughput.md`.
- [ ] **3.10 Make tests runnable in the container.** Add a `dev` build target to `docker/worker.Dockerfile` that includes test libraries, and mount `tests/` in `compose.yaml`. The production image must contain neither. Register the marker `engine` and skip it by default in `pyproject.toml`, so `uv run pytest` works on Windows without Stockfish.

## 7. Files
**New files**

- `src/chessdna/engine/scoring.py`, `src/chessdna/engine/stockfish.py`, `src/chessdna/engine/analysis.py`
- `src/chessdna/api/routers/analysis.py`
- `tests/unit/test_scoring.py`, `tests/property/test_scoring_properties.py`
- `tests/integration/test_analysis_jobs.py`, `tests/integration/test_stockfish_real.py`
- `docs/results/engine-throughput.md`, `docs/adr/0002-idempotent-analysis.md`

**Modified files:** `src/chessdna/jobs/tasks.py`, `src/chessdna/ingest/importer.py`, `src/chessdna/cli.py`, `docker/worker.Dockerfile`, `compose.yaml`

**Generated artifacts:** none

## 8. Constraints
- Limit the engine by nodes, not time. Threads=1, Hash=64.
- Never keep a transaction open while Stockfish runs.
- Redis messages carry only the job ID.
- Do not build facts, ML models, what-if or UI.

## 9. Interfaces and data contracts
- AnalysisProfile(name, nodes, multipv, threads, hash_mb); standard-v1 = 200000 nodes, 3 lines
- StockfishEngine.analyse(board: chess.Board, profile: AnalysisProfile) -> EngineResult
- win_prob_white(cp: int | None, mate: int | None) -> float
- win_prob_for(side: chess.Color, cp: int | None, mate: int | None) -> float
- classify_drop(drop: float) -> Severity | None
- claim_job(session: Session, job_id: int) -> AnalysisJob | None
- analyse_game(job_id: int) -> None

## 10. Error handling
- Engine crash: restart it and retry the job. After 3 attempts set failed and save last_error.
- Job already owned or done: exit without error.
- Illegal stored move: fail the job with the ply number.

## 11. Tests
- **Unit:** `win_prob_white(0, None)` is 0.5. +100 centipawns is about 0.59.
- **Property:** win probability rises with centipawns. White's and Black's values always add up to 1.
- **Integration with a fake engine:** two workers claim the same job, and exactly one succeeds. Running a finished job again changes no rows.
- **Failure scenario:** the fake engine raises after 30 positions. The next attempt evaluates only the rest.
- **Integration with real Stockfish (marked `engine`):** it finds mate in one in a fixture.
- **Manual:** run `docker compose kill worker-analysis` during a job, start it again, and confirm that the game finishes after the stale limit.
- **Commands:** `uv run pytest`, `docker compose exec worker-analysis pytest -m engine`

Avoid these mistakes:

- Holding a database transaction open during engine work. Claim, commit, compute, then write.
- Assuming a queue delivers each job once. Expect duplicates.
- Flipping the sign of evaluations in several places. Convert only in `win_prob_for`.
- Starting an engine for each position. Startup loads a large network, so reuse the process.
- Judging mistakes in raw centipawns. Going from +9 to +6 hardly matters, but 0 to -3 loses the game.

## 12. Expected outputs
Evaluations for every position, graded mistakes, two endpoints, a recovery command and a throughput table.

## 13. Acceptance criteria
- [ ] 50 of your games are analyzed, and the time is recorded
- [ ] A killed worker loses no job and creates no duplicates
- [ ] Stopping Redis and running `requeue-analysis` recovers all jobs
- [ ] You can explain your claim query line by line
- [ ] Ten detected blunders were checked by hand against Lichess analysis
- [ ] The severity stability check at 2,000,000 nodes is recorded

## 14. Commands
    docker compose up -d --build --wait
    uv run pytest
    docker compose exec worker-analysis pytest -m engine
    uv run python -m chessdna.cli requeue-analysis

## 15. Learning plan for this phase
**Understand first:** at-least-once delivery, idempotent jobs, row locks, win probability.

**Problems I solve before you show me an answer:**

1. A worker dies after 40 of 80 positions. How does the system notice, and how much work is lost?
2. Two workers receive the same job at the same moment. How do you make sure that only one runs it?
3. Redis loses everything. How do you get the queue back?
4. Why is losing 300 centipawns sometimes a disaster and sometimes nothing?

**Code I write (✍️):** task 3.3.

**Offer me these too:** the score math (3.1), `analyse_game` (3.4), the recovery command (3.7).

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
