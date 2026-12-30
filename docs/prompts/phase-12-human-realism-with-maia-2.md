# ChessDNA, Phase 12: Human Realism with Maia-2

## 1. Your role
Senior ML engineer who integrates third-party models carefully and explains their limits to users.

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
Phases 0 to 11 are complete. The coach uses FactBundle and a verifier. The analysis worker already loads LightGBM models. No PyTorch dependency exists yet.

## 4. Objective
Add the human view to the engine view. Stockfish says which move is best. Maia-2 estimates which moves players of a given rating choose. The coach can then say "Maia-2 estimates that about 2 in 10 players at your rating find this move", as a fact with a source.

## 5. Dependencies
- **Previous phases:** 3, 5, 6, 7, 8
- **Existing files:** `facts/line.py`, `coach/service.py`, `jobs/worker.py`
- **Libraries:** maia2 0.11 (MIT), which needs Python 3.10 to 3.12 and `torch>=2.8,<2.9`
- **External services:** weights are downloaded once, during the image build
- **Environment variables:** `MAIA_MODEL_TYPE` (`rapid` or `blitz`), `MAIA_CACHE_DIR`
- **Tools:** none new

## 6. Implementation requirements
- [ ] **12.1 Test it first in isolation.** Install `maia2` in the `human` dependency group, run its example on five positions, and note load time, memory and time per position on your CPU. Add the pytest marker `maia`, skipped by default like `engine`.
- [ ] **12.2 Write the wrapper** in `src/chessdna/human/maia.py`: `class HumanModel` with `predict(board, rating_self, rating_oppo) -> HumanPrediction`. Load the model once per worker process. `HumanPrediction` holds the top 10 moves with probabilities, and a `model_version` such as `maia2-blitz-0.11.0`.
- [ ] **12.3 Choose the model by game speed.** Use the blitz model for blitz games and the rapid model for rapid games.
- [ ] **12.4 Cache results** in `human_predictions` with migration `0006_human.py`. Round ratings to the nearest 100, so more requests hit the cache.
- [ ] **12.5 Compute after analysis,** only for the positions of mistakes. Other positions are computed on request.
- [ ] **12.6 Add the fact** `human_move_probability` for the best move and for the played move. Fixed wording by probability:

| Probability that players find the best move | Sentence |
|---|---|
| Under 0.25 | "Maia-2 estimates that few players around {rating} find {move} ({p}%)." |
| 0.25 to 0.50 | "Maia-2 estimates that fewer than half of players around {rating} find {move} ({p}%)." |
| Over 0.50 | "Maia-2 estimates that most players around {rating} find {move} ({p}%)." |

- [ ] **12.7 Teach the coach** to use it: a rarely found move is a learning opportunity, while a commonly found move that the user missed is a priority. Raise `PROMPT_VERSION`.
- [ ] **12.8 Check the numbers.** On 10,000 positions from March 25 to 31, 2018, compare Maia's probability with how often the move was really played. That period lies outside Maia-2's training window. Save a reliability plot.

## 7. Files
**New files**

- `src/chessdna/human/maia.py`
- `migrations/versions/0006_human.py`
- `ml/movemodel/maia_check.py`
- `tests/unit/human/test_maia_facts.py`, `tests/integration/test_human_predictions.py`
- `docs/results/maia-calibration.md`

**Modified files:** `pyproject.toml`, `docker/worker.Dockerfile`, `src/chessdna/db/models.py`, `src/chessdna/facts/types.py`, `src/chessdna/facts/line.py`, `src/chessdna/coach/prompts.py`, `src/chessdna/engine/analysis.py`, `web/src/components/MistakePanel.tsx`

**Generated artifacts:** Maia-2 weights in the worker image, a reliability plot

## 8. Constraints
- Use maia2 (MIT). Do not add Maia-3 (AGPL-3.0) to the product.
- Python 3.12 and torch>=2.8,<2.9, CPU build in the worker image. The API image must not contain torch.
- Every sentence names Maia-2 as the source.
- Do not train any model.

## 9. Interfaces and data contracts
- HumanModel.load(kind: Literal["blitz", "rapid"]) -> HumanModel
- HumanModel.predict(board: chess.Board, rating_self: int, rating_oppo: int) -> HumanPrediction(moves: dict[str, float], model_version: str)
- Table human_predictions, unique on (epd, rating_self, rating_oppo, model_version)
- New fact kind: human_move_probability with value = probability and detail = {move, rating, role: "best" | "played"}

## 10. Error handling
- If the model cannot load, log once, skip human facts and continue.
- Ratings outside the supported range are limited to it, and detail records this.

## 11. Tests
- **Unit:** probabilities are between 0 and 1, all moves are legal, and Black positions are handled correctly.
- **Unit:** each probability range gives the right sentence. Exactly 0.50 is tested.
- **Integration:** the second request for the same position and rating group does not run the model.
- **Edge cases:** positions with one legal move, promotions, ratings outside the model's range.
- **Failure scenario:** the model cannot load. The coach works without human facts.
- **Metrics:** move-match rate and reliability on the 10,000 positions.
- **Evaluation:** rerun Phase 7 on the tuning cases.
- **Commands:** `uv run pytest tests/unit/human`, `docker compose exec worker-analysis pytest -m maia`

Avoid these mistakes:

- Installing PyTorch with CUDA in the worker image. It adds gigabytes. Use the CPU build.
- Loading the model for every job.
- Treating Maia's win value as a win probability. Its documentation says it is an uncalibrated expected score.
- Testing on data from Maia's own training period.
- Saying "most opponents miss this" when the number is 45%.

## 12. Expected outputs
Cached human predictions, a new fact kind, updated coach prompt and a calibration report.

## 13. Acceptance criteria
- [ ] Every new mistake has a human probability for the best and the played move
- [ ] No sentence uses "most" unless the probability is above 0.50
- [ ] The reliability plot is saved and described
- [ ] The coach still works when the model is missing
- [ ] Phase 7 metrics did not get worse

## 14. Commands
    uv sync --group human
    uv run alembic upgrade head
    uv run pytest
    docker compose up -d --build --wait
    docker compose exec worker-analysis pytest -m maia

## 15. Learning plan for this phase
**Understand first:** best move versus likely move, running a model for inference, honest wording.

**Problems I solve before you show me an answer:**

1. The model says 45%. May the coach say "most players miss this"?
2. Loading the model takes seconds. Where should it be loaded, and how often?
3. On which games may you test Maia-2 without being unfair to other models?

**Code I write (✍️):** none fixed in this phase.

**Offer me these too:** choosing the sentence from the probability (12.6).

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
