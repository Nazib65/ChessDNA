# ChessDNA, Phase 11: Calibrated Blunder Predictor

## 1. Your role
Senior machine learning engineer focused on leakage, calibration and honest validation.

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
Phases 0 to 10 are complete. Offline positions with labels, clocks and time-based splits exist in Parquet. MLflow is set up. chessdna.facts provides board features. The product stores no risk values yet.

## 4. Objective
Estimate, before a move is played, how likely a player is to blunder. The probabilities must be calibrated: among positions marked 20%, about 20% should really contain a blunder. The product uses this to find situations that are risky for a player.

## 5. Dependencies
- **Previous phases:** 3, 5, 8, 9 (MLflow setup)
- **Existing files:** `ml/data/splits.py`, `positions.parquet`, `facts/`
- **Libraries:** lightgbm, scikit-learn, shap, mlflow
- **Datasets:** March 2018 positions, the recent month, and 2,000 unbiased games analyzed by you
- **Environment variables:** `BLUNDER_MODEL_PATH`
- **Tools:** the analysis worker, for one overnight run

## 6. Implementation requirements
- [ ] **11.1 Define the task precisely.** One row is a position where a player must move. The label is 1 if the played move loses at least 0.15 win probability. Leave out positions with only one legal move, and positions where the player's win probability is already below 0.15, since no blunder is possible there.
- [ ] **11.2 Write the features** in `src/chessdna/blunder/features.py`: `blunder_features(board, clock, ratings, opponent_move) -> dict[str, float]`.

| Group | Features |
|---|---|
| Player | rating, rating difference |
| Clock | seconds left before the move, share of initial time, increment |
| Position | phase, material, legal moves, own win probability, mobility, king safety |
| Danger | own and enemy hanging pieces, checks and captures available |
| Last move | capture, check, piece type |

- [ ] **11.3 Write down what is forbidden** in the module's docstring: the played move, the clock after the move, the time spent on it, the engine's best move, any later position, and the game result.
- [ ] **11.4 Decide on engine values.** Own win probability before the move needs an engine, but it is available because the product works after the game. Train one model with it and one without. Report both, because it raises the question of what "predicting" means.
- [ ] **11.5 Train baselines:** blunder rate by rating group and clock bucket, then logistic regression. Next, LightGBM with a small search of about 30 settings, chosen by log loss on the last 3 training days.
- [ ] **11.6 Calibrate** on March 21 to 24. Compare no calibration, Platt and isotonic, and choose there. Do not rebalance classes, since that destroys calibration.
- [ ] **11.7 Evaluate** on March 25 to 31: PR-AUC, log loss, Brier score, expected calibration error, and a reliability diagram for each rating group. Resample by game for intervals.
- [ ] **11.8 Test outside the comfort zone:**
  1. Holdout players
  2. The recent month
  3. 2,000 games drawn at random from *all* March 25 to 31 games and analyzed with your own Stockfish. At about 7 seconds per game, this takes around 4 hours. It measures selection bias and the effect of a newer engine.
- [ ] **11.9 Explain the model** with SHAP on 5,000 test positions. Check that directions make sense, such as less time leading to more risk.
- [ ] **11.10 Serve it.** `blunder/predictor.py` loads the model in the analysis worker and writes `position_risks` (migration `0005_risks.py`). Show it in the viewer as "players in this situation blunder about 1 in 5 times".
- [ ] **11.11 Add a CI gate.** On a fixed sample of 20,000 test rows, the build fails if log loss is worse than the logistic baseline or calibration error passes the limit you record.

## 7. Files
**New files**

- `src/chessdna/blunder/features.py`, `src/chessdna/blunder/predictor.py`
- `ml/blunder/build.py`, `ml/blunder/train.py`, `ml/blunder/evaluate.py`
- `migrations/versions/0005_risks.py`
- `tests/unit/blunder/test_features.py`, `tests/ml/test_blunder_gate.py`
- `tests/fixtures/ml/blunder_gate.parquet`
- `docs/results/blunder-predictor.md` (includes a model card)

**Modified files:** `src/chessdna/db/models.py`, `src/chessdna/engine/analysis.py`, `src/chessdna/facts/types.py` (adds `blunder_risk`), `web/src/components/MistakePanel.tsx`, `.github/workflows/ci.yml`

**Generated artifacts:** `artifacts/blunder/<version>/`, MLflow runs, reliability plots

## 8. Constraints
- Forbidden features: played move, clock after the move, time spent, best move, later positions, game result.
- No class rebalancing. Tune only on training days, calibrate only on calibration days.
- Feature code lives in chessdna.blunder.features and is shared.
- 16 GB RAM: sample rows with DuckDB before loading.
- Do not build Maia, the recommender or per-user models.

## 9. Interfaces and data contracts
- blunder_features(board: chess.Board, clock: ClockState, ratings: Ratings, opponent_move: chess.Move | None, win_prob: float | None) -> dict[str, float]
- BlunderPredictor.load(path: Path); .predict_proba(rows: list[dict[str, float]]) -> np.ndarray
- Table position_risks(position_id, model_version, probability)
- New fact kind: blunder_risk

## 10. Error handling
- A feature list that differs from metadata.json stops model loading.
- A missing model disables risk values with a warning. Analysis continues.
- Missing clocks are passed as missing values, not as zero.

## 11. Tests
- **Leakage test:** change the played move and everything after it. The features must stay the same.
- **Shuffle test:** with shuffled training labels, PR-AUC falls to the blunder rate.
- **Consistency:** 200 positions give identical features from Parquet and from Postgres.
- **Unit:** the first move of a game has a valid clock and no opponent move.
- **Failure scenario:** a missing model file leaves risk empty, and analysis still finishes.
- **Metrics:** those listed in 11.7, always next to both baselines.
- **Manual:** read the 20 most confident wrong predictions.
- **Commands:** `uv run --group ml python -m ml.blunder.train`, `uv run --group ml python -m ml.blunder.evaluate`, `uv run --group ml pytest tests/ml/test_blunder_gate.py`

Avoid these mistakes:

- Using Lichess's clock value on the current move. It includes the time spent on it.
- Celebrating a high ROC-AUC. With rare blunders, look at PR-AUC and calibration.
- Resampling single positions for intervals. Positions from one game are related.
- Looking at the test set repeatedly while tuning.
- Presenting risk as the user's personal weakness. It describes *similar players in similar positions*.

## 12. Expected outputs
A calibrated model with baselines, reliability plots, SHAP summary, external tests, stored risks and a CI gate.

## 13. Acceptance criteria
- [ ] The leakage and shuffle tests pass
- [ ] The model beats both baselines on log loss, with intervals, or the report explains why not
- [ ] Reliability diagrams exist for each rating group
- [ ] Results on the unbiased and recent samples are published, even if worse
- [ ] The CI gate fails when you break a feature on purpose

## 14. Commands
    uv run --group ml python -m ml.blunder.build
    uv run --group ml python -m ml.blunder.train
    uv run --group ml python -m ml.blunder.evaluate
    uv run --group ml pytest tests/ml
    uv run alembic upgrade head ; uv run pytest

## 15. Learning plan for this phase
**Understand first:** what is known before the move, calibration, log loss and PR-AUC, SHAP.

**Problems I solve before you show me an answer:**

1. For each planned feature: could you know it before the move is played?
2. The model ranks positions well but says 40% where 20% is true. Does it matter, and how do you repair it?
3. The labels come from games that players chose to analyze. What could that do to your results?

**Code I write (✍️):** none fixed in this phase.

**Offer me these too:** the leakage test, the reliability diagram (11.7), the feature function (11.2).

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
