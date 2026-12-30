# ChessDNA, Phase 15: Puzzle Recommender

## 1. Your role
Senior recommender-systems engineer who designs careful offline evaluations.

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
Phases 0 to 14 are complete. Users have motif, context and weakness profiles. March 2018 Parquet data and the puzzle file are on disk. The app is deployed. The student writes ndcg_at_k personally.

## 4. Objective
Recommend puzzles that match the mistakes a player is likely to repeat, and measure whether this beats recommending popular puzzles. It turns the weakness profile into something the user can practice.

## 5. Dependencies
- **Previous phases:** 8, 9, 10
- **Existing files:** `ml/data/splits.py`, `habits/motifs.py`, `habits/profile.py`
- **Libraries:** lightgbm, mlflow
- **Datasets:** the puzzle file, and March 2018 players with enough analyzed games
- **Environment variables:** `RECOMMENDER_MODEL_PATH`
- **Tools:** the engine workers, for possible overnight runs

## 6. Implementation requirements
- [ ] **15.1 State the core idea** in `docs/results/recommender.md` before coding. Lichess does not publish who solved which puzzle. So relevance means: *does this puzzle train a motif the player gets wrong in the following days?* This measures targeting. It does not show that players improve.
- [ ] **15.2 Choose the players.** Take March 2018 players with at least 10 analyzed games before a cutoff day and 10 after it. Phase 8 tells you how many exist. If fewer than 500, analyze more games of sampled players. 6,000 games take about 12 hours on your laptop.
- [ ] **15.3 Build the queries** in `ml/recommend/build.py`. One query is a player at a cutoff day. Features use only mistakes *before* the cutoff. Labels use only mistakes *after* it. Split by player, so no player is in both training and test.
- [ ] **15.4 Build the candidates.** 200 puzzles per query with rating within ±200 of the player's puzzle level. Draw them evenly across motifs, and use the same list for every method. Lichess puzzle ratings and game ratings are different scales, so estimate the offset and write it down.
- [ ] **15.5 Define relevance grades:**

| Grade | Meaning |
|---|---|
| 3 | A puzzle motif is among the player's two most costly motifs after the cutoff, and the phase matches |
| 2 | Same, but the phase differs |
| 1 | The motif appears at least once after the cutoff |
| 0 | None of these |

- [ ] ✍️ **15.6 Write `ndcg_at_k(relevance_in_ranked_order, k) -> float`** in `ml/recommend/metrics.py`. Decide what happens if no candidate is relevant, and document it.
- [ ] **15.7 Write three baselines:** random, popularity (`NbPlays × Popularity`), and *recent weakness*, which ranks by how often the player missed the motif before the cutoff.
- [ ] **15.8 Train LambdaMART** with player features (motif rates, phase rates, rating), puzzle features (motifs, phase, rating, popularity) and match features (rate of this motif for this player, rating distance). Feature code goes in `src/chessdna/recommend/features.py`.
- [ ] **15.9 Evaluate** NDCG@10 per method with bootstrap intervals over players. Break results down by history length. If the ranker does not clearly beat *recent weakness*, ship the simple rule and say so. That is a good engineering story.
- [ ] **15.10 Check for circular results.** Features and labels both come from your motif classifier, so its habits could inflate scores. Repeat the evaluation with labels that use only very confident motifs, and report both.
- [ ] **15.11 Serve it.** Load about 100,000 good puzzles into `puzzles` with migration `0007_puzzles.py`. `recommend/ranker.py` picks candidates in SQL, ranks them, limits repeats of one motif to 3 in 10, and never repeats a solved puzzle.
- [ ] **15.12 Build the training page** `/train`: play the solution, get instant feedback, and see *why* this puzzle was chosen. Store shown puzzles and attempts, including rank and model version.

## 7. Files
**New files**

- `ml/recommend/build.py`, `ml/recommend/metrics.py`, `ml/recommend/train.py`, `ml/recommend/evaluate.py`
- `src/chessdna/recommend/features.py`, `src/chessdna/recommend/ranker.py`
- `src/chessdna/api/routers/puzzles.py`
- `migrations/versions/0007_puzzles.py`
- `web/src/app/train/page.tsx`, `web/src/components/PuzzleBoard.tsx`
- `tests/unit/recommend/test_ranker.py`, `tests/ml/test_ndcg.py`, `tests/ml/test_recommend_leakage.py`
- `docs/results/recommender.md`

**Modified files:** `src/chessdna/db/models.py`, `src/chessdna/cli.py`, `.github/workflows/ci.yml`

**Generated artifacts:** `artifacts/recommend/<version>/`, evaluation tables

## 8. Constraints
- Lichess publishes no per-user puzzle attempts. Do not invent interaction data.
- Features use data before the cutoff only. Split by player.
- Use identical candidates for every method.
- Report the recent-weakness baseline prominently.
- Do not change the coach.

## 9. Interfaces and data contracts
- ndcg_at_k(relevance: Sequence[int], k: int) -> float, gain = 2^rel - 1, discount = 1/log2(rank + 1)
- recommend_features(profile: WeaknessProfile, puzzle: Puzzle, rating: int) -> dict[str, float]
- PuzzleRanker.recommend(session, user_id: int, n: int = 10) -> list[Recommendation(puzzle_id, score, reason, model_version)]
- GET /me/puzzles/next?n=10; POST /puzzles/{id}/attempts body {"moves": [uci], "ms_spent": int}

## 10. Error handling
- Missing model: use the recent-weakness rule and mark model_version as rule-v1.
- Illegal or unfinished attempts return 422.
- A user without a profile gets starter puzzles, not an error.

## 11. Tests
- **Unit, NDCG:** a perfect order gives 1.0. Relevance `[0, 3]` gives about 0.63. Results match scikit-learn's `ndcg_score`, given the same gain formula.
- **Leakage:** no feature uses a mistake after the cutoff, and no player appears in two splits.
- **Unit, ranker:** solved puzzles never return, and at most 3 of 10 share a motif.
- **Edge cases:** a player without history gets well-rated popular puzzles near their level. A puzzle can have several correct mates in one.
- **CI gate:** on a fixed sample, NDCG@10 must stay above the popularity baseline.
- **Manual:** look at your own ten recommendations. Do they fit your profile?
- **Commands:** `uv run --group ml python -m ml.recommend.train`, `uv run --group ml python -m ml.recommend.evaluate`, `uv run --group ml pytest tests/ml`

Avoid these mistakes:

- Forgetting to play the first puzzle move before showing the board.
- Sorting players into random row splits. Rows of one player would leak.
- Claiming "improves chess" from NDCG. It measures targeting.
- scikit-learn uses the relevance itself as gain, while many papers use `2^relevance - 1`. State your choice.
- Hiding the strong simple baseline because the model loses to it.

## 12. Expected outputs
An evaluated ranker, results for four methods, a training page and stored attempts.

## 13. Acceptance criteria
- [ ] The relevance definition was written before results existed
- [ ] NDCG@10 with intervals is reported for all four methods
- [ ] The circularity check is reported
- [ ] The shipped method is justified by numbers
- [ ] A user can solve recommended puzzles, and attempts are stored

## 14. Commands
    uv run --group ml python -m ml.recommend.build
    uv run --group ml python -m ml.recommend.train
    uv run --group ml python -m ml.recommend.evaluate
    uv run alembic upgrade head ; uv run pytest
    npm --prefix web run gen:api ; npm --prefix web run test

## 15. Learning plan for this phase
**Understand first:** ranking versus classification, NDCG, learning to rank, baselines.

**Problems I solve before you show me an answer:**

1. Nobody publishes who solved which puzzle. What could "a good recommendation" mean instead?
2. Which simple rule could beat your model? Build that one first.
3. Features and labels come from the same classifier. Why is that a problem?

**Code I write (✍️):** task 15.6.

**Offer me these too:** the recent-weakness baseline (15.7), the diversity rule (15.11).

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
