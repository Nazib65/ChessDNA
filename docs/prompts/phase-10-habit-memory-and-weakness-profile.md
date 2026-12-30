# ChessDNA, Phase 10: Habit Memory and Weakness Profile

## 1. Your role
Senior full-stack and data engineer who turns noisy statistics into honest user-facing insights.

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
Phases 0 to 9 are complete: mistakes carry motif and context labels, the coach uses FactBundle, the evaluation harness exists, and Postgres runs from the pgvector image.

## 4. Objective
Connect mistakes across games. The user sees which weaknesses repeat and when, and the coach can say "this is similar to your game from March 4" with a real link behind it.

## 5. Dependencies
- **Previous phases:** 5, 6, 7, 9
- **Existing files:** `habits/motifs.py`, `habits/context.py`, `coach/service.py`, tables `mistake_motifs` and `mistake_contexts`
- **Libraries:** pgvector (Python package). The database image already includes the extension
- **Datasets:** your analyzed games. Aim for at least 200 mistakes
- **Environment variables:** none new
- **Tools:** none new

## 6. Implementation requirements
- [ ] **10.1 Define the vector** in `habits/embedding.py`: `embed_mistake(mistake, facts, motifs, context) -> np.ndarray` with 64 numbers. Use motif probabilities (missed and allowed), fact values, phase, clock, material and moved piece. Scale each group with fixed statistics saved in the repository, and give groups weights, so no group dominates. Store an `embedding_version`.
- [ ] **10.2 Store vectors** with migration `0004_embeddings.py`: enable the `vector` extension and create `mistake_embeddings`. Compute vectors after labeling.
- [ ] **10.3 Search** in `habits/retrieval.py`: `similar_mistakes(mistake_id, k=5) -> list[SimilarMistake]`. Always filter by `user_id`, exclude the same game, and return only *earlier* mistakes. Use exact search without an index.
- [ ] **10.4 Compute the profile** in `habits/profile.py`: `build_profile(user_id, window_days=90) -> WeaknessProfile`.
  - For each phase, clock bucket and evaluation state: mistakes per 100 user moves in that situation.
  - For each motif: missed and allowed counts per 100 moves.
  - Smooth small samples toward the user's overall rate: `(mistakes + 50 × overall_rate) / (moves + 50)`.
  - Hide a weakness with fewer than 5 mistakes or 100 moves.
  - Compare with rating-group averages from Phase 8 for phase and clock. Store them in a small versioned JSON file.
- [ ] **10.5 Rank weaknesses** by lost win probability per game, not by count. Ten small errors can matter less than two lost games.
- [ ] **10.6 Add history facts** of kind `history_count`: "You missed a fork in 6 of your last 40 games." Text and numbers come from SQL. Links to games are part of `detail`.
- [ ] **10.7 Add endpoints** `GET /me/profile` and `GET /mistakes/{id}/similar`. Cache the profile in Redis for 10 minutes, and clear it after new analysis.
- [ ] **10.8 Build the page** `/profile`: top three weaknesses in plain sentences, a chart by situation, a trend by month, and links to example positions. Add a "Seen before" section to the coach panel.
- [ ] **10.9 Check search quality.** For 40 mistakes, judge the top 5 results as similar or not, mixed with 5 random mistakes and without knowing which is which. Report Precision@5 against random.

## 7. Files
**New files**

- `src/chessdna/habits/embedding.py`, `src/chessdna/habits/retrieval.py`, `src/chessdna/habits/profile.py`
- `src/chessdna/habits/data/rating_baselines.json`, `src/chessdna/habits/data/embedding_scaler.json`
- `src/chessdna/api/routers/profile.py`
- `migrations/versions/0004_embeddings.py`
- `web/src/app/profile/page.tsx`, `web/src/components/WeaknessCard.tsx`, `web/src/components/SimilarMistakes.tsx`
- `tests/unit/habits/test_profile.py`, `tests/integration/test_retrieval.py`
- `docs/results/similarity.md`

**Modified files:** `src/chessdna/db/models.py`, `src/chessdna/facts/types.py`, `src/chessdna/coach/service.py`, `src/chessdna/engine/analysis.py`, `src/chessdna/cli.py`

**Generated artifacts:** none

## 8. Constraints
- Every query for user data filters by user_id in SQL.
- No vector index unless a measurement shows it is needed.
- Numbers in coach messages come from facts, never from the LLM.
- Do not build blunder prediction, Maia or the recommender.

## 9. Interfaces and data contracts
- embed_mistake(...) -> np.ndarray with shape (64,), float32
- similar_mistakes(session, user_id: int, mistake_id: int, k: int = 5) -> list[SimilarMistake(mistake_id, game_id, distance, played_at)]
- build_profile(session, user_id: int, window_days: int = 90) -> WeaknessProfile(weaknesses: list[Weakness])
- Weakness(kind, key, rate_per_100, baseline_rate, mistakes, moves, win_prob_lost_per_game, example_mistake_ids)
- New fact kind: history_count

## 10. Error handling
- Too little data: return an empty list and insufficient_data=true, not an error.
- A missing embedding is skipped and queued for computation.

## 11. Tests
- **Unit:** 1 mistake in 2 moves does not outrank 30 mistakes in 400 moves.
- **Unit:** the same mistake always gives the same vector. No value is missing or infinite.
- **Integration:** user A never sees user B's mistakes, even if B has an identical position.
- **Integration:** results contain only earlier games.
- **Edge cases:** a new user with one game, a user without mistakes, a mistake without a motif.
- **Metric:** Precision@5 against random.
- **Manual:** does your own profile match what you know about your play? Write down surprises.
- **Commands:** `uv run pytest tests/unit/habits tests/integration/test_retrieval.py`

Avoid these mistakes:

- Forgetting the user filter in vector search. This is a privacy bug.
- Showing "your weakness is X" from three examples.
- Mixing vectors from different versions. Filter by `embedding_version`.
- Letting the LLM count. Numbers come only from SQL.
- Reading a cause into a pattern. "More mistakes below 20% clock" does not prove that the clock caused them.

## 12. Expected outputs
Profile and similarity endpoints, a profile page, history facts for the coach and a similarity report.

## 13. Acceptance criteria
- [ ] The profile page shows weaknesses with rates and sample sizes
- [ ] Similar mistakes are clearly better than random in the blind check, or the report says they are not
- [ ] An isolation test proves users cannot see each other's data
- [ ] The coach mentions past games only through `history_count` facts
- [ ] The Phase 7 evaluation was rerun, and the false-claim rate did not get worse

## 14. Commands
    uv run alembic upgrade head
    uv run pytest
    npm --prefix web run gen:api ; npm --prefix web run test
    curl http://localhost:8000/api/v1/me/profile

## 15. Learning plan for this phase
**Understand first:** vectors and cosine similarity, rates versus counts, smoothing.

**Problems I solve before you show me an answer:**

1. A user made 1 mistake in 2 endgame moves. Is the endgame their weakness?
2. What makes two mistakes similar? What should your vector contain?
3. How do you check that search results are good, when you know what you hope to see?

**Code I write (✍️):** none fixed in this phase.

**Offer me these too:** the smoothed rate query (10.4), `similar_mistakes` (10.3).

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
