# ChessDNA, Phase 8: Offline Data Pipeline

## 1. Your role
Senior data engineer who builds small, reproducible pipelines on a single machine.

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
The product code from Phases 0 to 7 exists. chessdna.lichess.parser and chessdna.engine.scoring define clock, phase and score rules. No ml/ folder exists yet. The student writes splits.py and test_leakage.py personally.

## 4. Objective
Turn one Lichess month into clean Parquet tables that every model can train on, with splits that do not leak the future. Phases 11, 15 and 17 all start from these files, so mistakes here would spoil every later result.

## 5. Dependencies
- **Previous phases:** 2 (parser rules), 3 (`engine/scoring.py`). It does not depend on Phases 4 to 7
- **Libraries:** duckdb, pyarrow, zstandard, chess, matplotlib
- **Datasets:** `lichess_db_standard_rated_2018-03.pgn.zst` (6.57 GB, CC0). About 1 GB from the start of a month after July 2025
- **Environment variables:** `DATA_DIR`
- **Tools:** about 40 GB of free disk space (your laptop has 240 GB)

## 6. Implementation requirements
- [ ] **8.1 Download** with `ml/data/download.py --month 2018-03`. Resume with HTTP ranges, and compare with Lichess's published checksum. At the 1.1 to 3.4 MB/s seen in tests, expect 30 to 100 minutes. Add `--max-bytes` for the recent month.
- [ ] **8.2 Filter while streaming** in `ml/data/build_games.py`. Never write the uncompressed PGN, which would be about 47 GB. Keep a game if:
  - The estimated duration (`base + 40 × increment` seconds) is from 180 to 1499, which means blitz or rapid. Use `TimeControl`, not the event name.
  - It is rated standard chess, no player is a bot, it has clocks and at least 20 plies.
- [ ] **8.3 Sample players, not games.** Keep a game if `hash(player) % 100 < P` for White or Black, or if it has evaluations. Record which rule matched in `sample_reason`. Start with `P = 5`. Replace usernames with salted hashes before writing.
- [ ] **8.4 Write `games.parquet`:** `game_id`, `player_white_hash`, `player_black_hash`, ratings, `initial_s`, `increment_s`, `speed`, `result`, `termination`, `started_at`, `eco`, `has_evals`, `sample_reason`, `moves_uci`, `clocks_s`, `evals_cp`, `evals_mate`.
- [ ] **8.5 Write `positions.parquet`** with `ml/data/build_positions.py`, only for games with evaluations. Columns: `game_id`, `ply`, `epd`, `player_hash`, `rating`, `clock_before_s`, `phase`, `win_prob_before`, `win_prob_after`, `drop`, `is_blunder`, `move_uci`. Use the Phase 3 scoring functions. Run with several processes and write one file per chunk.
- [ ] **8.5b Keep the test runs separate.** Exclude `tests/ml` from the default pytest paths, because it needs the `ml` packages. CI runs it as its own job.
- [ ] ✍️ **8.6 Write the split** in `ml/data/splits.py`: `assign_split(started_at) -> "train" | "calib" | "test"`. March 1 to 20 is training, 21 to 24 calibration, 25 to 31 test. Also provide `is_holdout_player(player_hash)`, which reserves 10% of players for testing on unseen people.
- [ ] ✍️ **8.7 Write the leakage tests** in `tests/ml/test_leakage.py`. No game in two splits. Every training game is earlier than every test game. No holdout player appears in training.
- [ ] **8.8 Explore the data** in `ml/data/eda.py` and write `docs/data/eda-2018-03.md`. Answer:
  - How do blunder rates change with rating, clock and phase?
  - How do games with evaluations differ from all games?
  - How many players have at least 20 games with evaluations? (needed in Phase 15)
- [ ] **8.9 Write the data card** `docs/data/lichess-2018-03.md`: source, license, filters, row counts, known problems, and the exact command.

## 7. Files
**New files**

- `ml/data/download.py`, `ml/data/build_games.py`, `ml/data/build_positions.py`, `ml/data/splits.py`, `ml/data/eda.py`
- `tests/ml/test_build_games.py`, `tests/ml/test_leakage.py`
- `tests/fixtures/pgn/mini.pgn` — 30 games covering all filter rules
- `docs/data/lichess-2018-03.md`, `docs/data/eda-2018-03.md`

**Modified files:** `pyproject.toml` (`ml` group, test paths), `.env.example`, `.github/workflows/ci.yml`

**Generated artifacts:** `data/raw/*.zst`, `data/processed/2018-03/games/*.parquet`, `data/processed/2018-03/positions/*.parquet`, `data/processed/2018-03/manifest.json`

## 8. Constraints
- 16 GB RAM on Windows 11. Stream the file and never store the uncompressed PGN.
- Multiprocessing must work with the spawn start method: use a main guard and top-level functions.
- chessdna must never import ml. Reuse chessdna functions instead of copying rules.
- Store only salted hashes of usernames.
- Do not train models.

## 9. Interfaces and data contracts
- download_month(month: str, dest: Path, max_bytes: int | None = None) -> Path
- build_games(source: Path, out_dir: Path, player_percent: int, max_games: int | None = None) -> Manifest
- build_positions(games_dir: Path, out_dir: Path, workers: int) -> Manifest
- assign_split(started_at: datetime) -> Literal["train", "calib", "test"]
- is_holdout_player(player_hash: str) -> bool

## 10. Error handling
- A malformed game is counted and skipped. If more than 1% fail, stop with an error.
- A wrong checksum deletes nothing. It reports the problem and exits.
- Output goes to a temporary folder and is renamed only when complete.

## 11. Tests
- **Unit:** the mini PGN gives exactly the expected games. 180+0 is blitz, 600+0 is rapid, 60+0 is removed.
- **Unit:** clock and score values match the Phase 2 parser and Phase 3 functions for the same game.
- **Leakage tests** run on a sample in CI and on the full data on your laptop.
- **Data checks:** win probabilities are between 0 and 1, no duplicate `game_id`, under 1% missing clocks.
- **Edge cases:** missing ratings (`?`), a cut-off last game in a partial file, evaluations missing after checkmate.
- **Manual:** compare three random games with their Lichess pages.
- **Commands:** `uv run --group ml pytest tests/ml`, `uv run --group ml python -m ml.data.build_games --month 2018-03 --max-games 100000`

Avoid these mistakes:

- Parsing 20 million games with `chess.pgn`. Filter on header lines first, and parse only what you keep.
- Running the full month before testing on 100,000 games.
- Using event names for speed. Some early-2018 games say "Rated Standard game" instead of rapid.
- Loading everything into pandas. With 16 GB of RAM, let DuckDB scan the files.
- Calling the evaluated games "random". Users asked for that analysis.

## 12. Expected outputs
Two Parquet datasets with a manifest, passing leakage tests, an exploration report and a data card.

## 13. Acceptance criteria
- [ ] The full month is processed, and the manifest records counts, filters, seed and commit
- [ ] Running the pipeline twice gives the same row counts
- [ ] Leakage tests pass on the full data
- [ ] You can say how evaluated games differ from all games
- [ ] The number of players with 20+ evaluated games is known

## 14. Commands
    uv sync --group ml
    uv run --group ml pytest tests/ml
    uv run --group ml python -m ml.data.download --month 2018-03
    uv run --group ml python -m ml.data.build_games --month 2018-03 --max-games 100000
    uv run --group ml python -m ml.data.build_positions --month 2018-03 --workers 5

## 15. Learning plan for this phase
**Understand first:** data leakage, time-based splits, column storage, sampling.

**Problems I solve before you show me an answer:**

1. List every way in which the test data could leak into training here.
2. You can keep 5% of the data. 5% of what, if later models need player histories?
3. The file is 47 GB unpacked, and you have 16 GB of memory. How do you process it?

**Code I write (✍️):** task 8.6, task 8.7.

**Offer me these too:** three exploration queries in DuckDB (8.8), the game filter (8.2).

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
