# ChessDNA, Phase 9: Motif Classifier and Mistake Context

## 1. Your role
Senior machine learning engineer who values honest evaluation over high scores.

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
Phases 0 to 8 are complete: product with grounded coach, evaluation harness, and ml/ with data pipeline and splits. Mistakes have engine lines but no motif or context labels.

## 4. Objective
Label each mistake with *what* was missed (fork, pin, back-rank mate) and *when* it happened (low clock, endgame, just after a capture). These labels turn single errors into habits, and they feed the profile, the recommender and the coach.

## 5. Dependencies
- **Previous phases:** 3, 5, 8 (`ml/` setup)
- **Existing files:** `facts/`, `engine/scoring.py`, `jobs/tasks.py`
- **Libraries:** lightgbm, scikit-learn, mlflow
- **Datasets:** `lichess_db_puzzle.csv.zst` (about 311 MB, CC0)
- **Environment variables:** `MLFLOW_TRACKING_URI`, `MOTIF_MODEL_PATH`
- **Tools:** MLflow, run locally

## 6. Implementation requirements
- [ ] **9.1 Fix the motif list** using real Lichess theme names: `fork`, `pin`, `skewer`, `discoveredAttack`, `hangingPiece`, `trappedPiece`, `deflection`, `attraction`, `capturingDefender`, `backRankMate`, `promotion`, `mate`.
- [ ] **9.2 Build the dataset** in `ml/motif/build.py`. In the puzzle file, the FEN is *before* the opponent's move: play the first move, and the solution starts with the second. Sample about 600,000 puzzles with a popularity of at least 80 and 100 plays. Split by game ID from `GameUrl`, because one game can give several puzzles.
- [ ] **9.3 Write the features** in `src/chessdna/habits/motif_features.py`: `motif_features(board, line) -> dict[str, float]`. Use the position plus the first three half-moves of the line:
  - Moving piece, captures, checks and promotions at each step
  - Phase 5 facts before and after the first move
  - Number of enemy pieces attacked by the moved piece, pieces lined up with king or queen, back-rank escape squares, material change

  Training and serving import this same function.
- [ ] **9.4 Train baselines first:** always predict the class frequency, then logistic regression. Then train one LightGBM model per motif. Log data version, parameters, metrics and model to MLflow.
- [ ] **9.5 Choose thresholds** per motif on the validation set, then report on the test set: PR-AUC and F1 per class, macro-F1, and a table of motifs that are often confused.
- [ ] **9.6 Write the tactic rule** in `habits/motifs.py`: `is_tactical(engine_result, side) -> bool`. It is true if the best line beats the second-best by at least 0.15 win probability, or if it forces mate. Puzzles have one clearly best move, so this keeps real positions close to the training data. Otherwise store `none`.
- [ ] **9.7 Label two sides of each mistake:** `label_mistake(mistake) -> list[MotifLabel]`.
  - `missed`: the position before the user's move, with the engine's best line.
  - `allowed`: the position after the user's move, with the opponent's best line.
- [ ] **9.8 Label 200 real mistakes yourself.** Use a small command-line tool that shows the board link and hides the model's answer. Compare with the model and write `docs/results/motif-transfer.md`. Expect lower scores than on puzzles.
- [ ] **9.9 Add context labels** in `habits/context.py` using fixed rules:

| Column | Values |
|---|---|
| `phase` | opening, middlegame, endgame |
| `clock_bucket` | over 50%, 20 to 50%, 5 to 20%, under 5% of initial time |
| `eval_state` | winning (win probability ≥ 0.75), equal, losing (≤ 0.25) |
| `opponent_move_kind` | capture, check, pawn move, quiet piece move, castling, none |

- [ ] **9.10 Store labels** with migration `0003_habits.py`. Run labeling at the end of `analyse_game`, and add `chessdna.cli relabel` for old mistakes.

## 7. Files
**New files**

- `ml/motif/build.py`, `ml/motif/train.py`, `ml/motif/evaluate.py`, `ml/motif/label_real.py`
- `src/chessdna/habits/motif_features.py`, `src/chessdna/habits/motifs.py`, `src/chessdna/habits/context.py`
- `migrations/versions/0003_habits.py`
- `tests/unit/habits/test_motif_features.py`, `tests/unit/habits/test_context.py`, `tests/ml/test_motif_split.py`
- `docs/results/motif-classifier.md`, `docs/results/motif-transfer.md`

**Modified files:** `src/chessdna/db/models.py`, `src/chessdna/engine/analysis.py`, `src/chessdna/facts/types.py` (adds kind `motif`), `src/chessdna/facts/extract.py`, `src/chessdna/cli.py`, `docker/worker.Dockerfile`

**Generated artifacts:** `artifacts/motif/<version>/` with models, thresholds and `metadata.json`

## 8. Constraints
- Feature code lives in chessdna.habits and is imported by training code.
- Do not copy code from lichess-puzzler (AGPL-3.0).
- Baselines come before LightGBM. No neural networks.
- The student labels the 200 real mistakes. Build the tool, never the labels.
- Do not build the profile page, embeddings or recommender.

## 9. Interfaces and data contracts
- motif_features(board: chess.Board, line: list[chess.Move]) -> dict[str, float]
- is_tactical(result: EngineResult, side: chess.Color) -> bool
- MotifClassifier.load(path: Path); .predict(board, line) -> dict[str, float]
- label_mistake(mistake: Mistake) -> list[MotifLabel(role, motif, probability, model_version)]
- mistake_context(position: Position, previous: Position | None, win_prob: float) -> MistakeContext
- Tables: mistake_motifs, mistake_contexts

## 10. Error handling
- A missing model file disables motif labels with a warning. Analysis must still succeed.
- An unknown puzzle theme is ignored and counted.
- A feature list that differs from metadata.json stops model loading.

## 11. Tests
- **Unit:** for the sample puzzle `00sJb` from the Lichess page, the solver's position is reached after the first listed move.
- **Unit:** a position where a knight attacks king and rook gives a "pieces attacked" feature of at least 2.
- **Split test:** no game ID appears in two splits.
- **Consistency:** features from training code and serving code are identical for 100 positions.
- **Metrics:** PR-AUC per motif against its frequency, macro-F1, and scores on the 200 real mistakes.
- **Failure scenario:** a missing model file. Analysis still finishes, labels stay empty, and a warning is logged.
- **Manual:** look at 20 confident wrong predictions and group them by cause.
- **Commands:** `uv run --group ml python -m ml.motif.train`, `uv run --group ml python -m ml.motif.evaluate`, `uv run mlflow ui`

Avoid these mistakes:

- Forgetting to play the puzzle's first move. Every feature is then wrong.
- Splitting puzzles at random. Near-duplicates from one game leak.
- Reporting accuracy. With rare motifs, "never" scores very high.
- Using rating or play count as features. A real mistake has neither.
- Claiming puzzle scores as real-game scores.

## 12. Expected outputs
A tracked classifier with per-class results, a labeling tool, context labels and stored labels for existing mistakes.

## 13. Acceptance criteria
- [ ] The model beats both baselines on test macro-F1, or the report explains why not
- [ ] 200 real mistakes were labeled without seeing predictions
- [ ] Both puzzle and real-game scores are published
- [ ] Every analyzed mistake has context labels, and motif labels or `none`
- [ ] Any result can be traced to an MLflow run and a commit

## 14. Commands
    uv run --group ml python -m ml.motif.build
    uv run --group ml python -m ml.motif.train
    uv run --group ml python -m ml.motif.evaluate
    uv run alembic upgrade head
    uv run pytest
    uv run python -m chessdna.cli relabel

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
