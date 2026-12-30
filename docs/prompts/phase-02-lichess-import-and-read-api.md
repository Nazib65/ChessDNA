# ChessDNA, Phase 2: Lichess Import and Read API

## 1. Your role
Senior backend engineer experienced with third-party API integration and idempotent data ingestion.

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
Phases 0 and 1 are complete: settings, logging, errors, Compose, CI, and seven tables (users, import_jobs, games, positions, engine_evals, analysis_jobs, mistakes) with sessions and tests.

## 4. Objective
Import a player's finished games from Lichess, store every position with correct clock times, and serve them through an API. This completes your v0 (data + API) and gives every later phase real data.

## 5. Dependencies
- **Previous phases:** 0, 1
- **Existing files:** `db/models.py`, `db/session.py`, `api/main.py`
- **Libraries:** httpx, chess, rq, redis. Tests: respx
- **External services:** Lichess API, no token needed for public games
- **Environment variables:** `LICHESS_USER_AGENT`, `DEV_LICHESS_USERNAME`, `IMPORT_MAX_GAMES` (default 100)
- **Tools:** your own Lichess account with finished rated games

## 6. Implementation requirements
- [ ] **2.1 Build the client** in `src/chessdna/lichess/client.py`: `async def stream_user_games(username, max_games, since_ms=None) -> AsyncIterator[dict]`.
  - Call `GET https://lichess.org/api/games/user/{username}` with `Accept: application/x-ndjson`.
  - Parameters: `rated=true`, `perfType=blitz,rapid`, `clocks=true`, `evals=true`, `opening=true`, `division=true`, `finished=true`, `ongoing=false`.
  - Lichess asks for one request at a time. Hold a Redis lock named `lichess-api` during each call.
  - On 429, wait 60 seconds and retry, at most 3 times. Lichess returns the newest games first, so a restart uses `until` with the last saved game time.
- [ ] **2.2 Build the parser** in `src/chessdna/lichess/parser.py`: `parse_game(raw: dict, lichess_id: str) -> ParsedGame | SkippedGame`.
  - Replay the moves with python-chess and create one record per position, including the final one.
  - Skip variants, unrated games, games against bots, and games under 10 plies. Return the reason.
  - Store the opponent's rating, not the opponent's name.
- [ ] **2.3 Handle clocks correctly.** Lichess reports the time left *after* each move. `clock_after_ms` is that value. `clock_before_ms` is the same player's previous `clock_after_ms`, or the initial time on their first move. This is the only clock value known before the move is played.
- [ ] **2.4 Define the game phase** in one function, `phase_from_division(ply, division) -> "opening" | "middlegame" | "endgame"`, using the `division` field from Lichess. If it is missing, fall back to piece counts and test that rule.
- [ ] **2.5 Build the importer** in `src/chessdna/ingest/importer.py`: `import_games(import_job_id: int) -> ImportSummary`. Use one transaction per game. Insert with `ON CONFLICT DO NOTHING RETURNING id`. If no ID comes back, the game exists and its positions are skipped. Update `games_seen` and `games_inserted` as it runs.
- [ ] **2.6 Add the queue** in `src/chessdna/jobs/queues.py` with the names `imports`, `analysis` and `interactive`. `jobs/worker.py` starts a worker for the names given on the command line. Add a `worker-imports` service to Compose.
- [ ] **2.7 Add a development user.** `api/deps.py` has `get_current_user()`, which returns the user from `DEV_LICHESS_USERNAME`. The app refuses to start if this variable is set while `ENVIRONMENT=production`. Phase 13 replaces only this function.
- [ ] **2.8 Add the endpoints** in `api/routers/imports.py` and `api/routers/games.py`.
  - `POST /imports` with `{"max_games": 100}` returns 202 and the job. A second active import returns 409 with code `import_in_progress`.
  - `GET /imports/{id}` returns status and counts.
  - `GET /games?cursor=&limit=20&speed=` returns `{"items": [...], "next_cursor": "..."}`.
  - `GET /games/{id}` returns the game with its positions.
- [ ] **2.9 Save real fixtures.** Store five API games in `tests/fixtures/lichess/` with usernames replaced: a normal game, a checkmate, a time loss, one with castling and promotion, and a variant that must be skipped.

## 7. Files
**New files**

- `src/chessdna/lichess/client.py`, `src/chessdna/lichess/parser.py`
- `src/chessdna/ingest/importer.py`
- `src/chessdna/jobs/queues.py`, `src/chessdna/jobs/tasks.py`, `src/chessdna/jobs/worker.py`
- `src/chessdna/api/deps.py`, `src/chessdna/api/schemas.py`
- `src/chessdna/api/routers/imports.py`, `src/chessdna/api/routers/games.py`
- `docker/worker.Dockerfile`
- `tests/unit/test_parser.py`, `tests/unit/test_lichess_client.py`
- `tests/integration/test_importer.py`, `tests/contract/test_games_api.py`
- `tests/fixtures/lichess/*.json`

**Modified files:** `compose.yaml`, `src/chessdna/config.py`, `src/chessdna/api/main.py`, `.env.example`

**Generated artifacts:** none

## 8. Constraints
- Lichess: one request at a time, 60-second wait after a 429, finished games only.
- RQ workers run only in Linux containers, because the default worker uses fork.
- Do not add Stockfish, mistakes, login or a frontend.
- Do not store opponent usernames.

## 9. Interfaces and data contracts
- LichessClient.stream_user_games(username: str, max_games: int, since_ms: int | None = None, until_ms: int | None = None) -> AsyncIterator[dict]
- parse_game(raw: dict, lichess_id: str) -> ParsedGame | SkippedGame
- import_games(import_job_id: int) -> ImportSummary(games_seen, games_inserted, games_skipped)
- Queue names: imports, analysis, interactive
- get_current_user() -> User

## 10. Error handling
- Unknown Lichess user: job fails with code lichess_user_not_found.
- 429 after three waits: job fails with code lichess_rate_limited and can be restarted.
- One broken game is logged and skipped. It never stops the import.

## 11. Tests
- **Unit, parser:** a 40-move game gives 81 positions. Replaying the stored moves from the start gives the stored final FEN.
- **Unit, clocks:** for a 180+2 game with clocks 180, 179, 177, the third position's `clock_before_ms` is 180000, not 177000.
- **Unit, client:** a fake 429 causes one 60-second wait (with a fake clock) and then success.
- **Integration:** importing the same fixture twice leaves the same row counts.
- **Failure scenario:** the stream breaks after game 3. Three games are saved and the job is `failed` with a reason. A new import continues without duplicates.
- **Contract:** responses match the OpenAPI schema. Another user's game returns 404.
- **Manual:** import your own last 50 games and compare one with Lichess, including clocks.
- **Commands:** `uv run pytest`, `docker compose up -d --wait`, `curl -X POST http://localhost:8000/api/v1/imports -H "Content-Type: application/json" -d '{"max_games": 50}'`

Avoid these mistakes:

- Using the clock value attached to a move as "time before the move". This leaks the future into Phase 11.
- Sending parallel requests to Lichess. The API documentation asks for one at a time.
- Calling the real Lichess API in CI. Use fixtures.
- Putting personal details in the `User-Agent`. A project name and repository link are enough.
- Returning 403 for someone else's game. That reveals it exists. Return 404.

## 12. Expected outputs
Real games in Postgres, four endpoints, a worker container and a test suite that runs offline.

## 13. Acceptance criteria
- [ ] Your last 50 games are in Postgres and match Lichess
- [ ] Running the import again adds zero rows
- [ ] No opponent username is stored anywhere
- [ ] Clock tests pass for the first move, increments and missing clocks
- [ ] All tests run without internet access

## 14. Commands
    docker compose up -d --wait
    uv run alembic upgrade head
    uv run pytest
    curl http://localhost:8000/api/v1/games?limit=5

## 15. Learning plan for this phase
**Understand first:** transactions, idempotent inserts, streaming and rate limits, cursor pagination.

**Problems I solve before you show me an answer:**

1. The import fails at game 80 of 100. What should be in the database, and what happens on the next try?
2. Lichess gives the clock after each move. How do you find the time the player had before the move, including the first one?
3. A new game arrives while the user is reading page 2. How do you avoid showing a game twice?

**Code I write (✍️):** none fixed in this phase.

**Offer me these too:** clock handling in the parser (2.3), `import_games` (2.5).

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
