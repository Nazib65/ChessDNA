# ChessDNA, Phase 17: Human Move-Prediction Model

## 1. Your role
Senior deep learning engineer and patient teacher.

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
Phases 0 to 16 are complete. games.parquet with time-based splits exists, and Maia-2 runs in the product. The student writes the training loop in ml/movemodel/train.py personally.

## 4. Objective
Train your own PyTorch model that predicts the move a human at a given rating would play, compare three architectures, and test it fairly against Maia. This is mainly a learning and portfolio phase. The product already uses Maia-2, so this phase may slip without blocking anything.

## 5. Dependencies
- **Previous phases:** 8 (games and splits), 12 (Maia-2)
- **Existing files:** `ml/data/splits.py`, `games.parquet`
- **Libraries:** torch 2.8 with CUDA in a separate `train` group, numpy, mlflow
- **Datasets:** March 2018 games, and the recent month as a second test
- **Environment variables:** `DATA_DIR`
- **Tools:** your RTX 4050 (6 GB). Kaggle or Colab for longer runs

## 6. Implementation requirements
- [ ] **17.0 Separate the PyTorch builds.** The `human` group uses the CPU build and the `train` group the CUDA build. Declare them as conflicting groups in `pyproject.toml`, so uv can lock both.
- [ ] **17.1 Encode positions** in `ml/movemodel/encode.py`.
  - Input: 12 piece planes, castling and en passant planes, always from the side to move's point of view. For Black, flip the board and swap colors.
  - Extra inputs: own rating, opponent rating, clock share.
  - Target: one of 4,096 from-to pairs. Promotions count as queen. Drop the few other promotions and report how many.
- [ ] **17.2 Build the dataset** in `ml/movemodel/dataset.py`. Store bitboards as integers in memory-mapped files, about 110 bytes per position. 20 million positions need about 2.2 GB. Skip the first 10 plies and moves with less than 30 seconds left, as in bullet-like time trouble. Balance rating groups.
- [ ] **17.3 Start with simple baselines:** a random legal move, the most frequent legal from-to pair in training, and Stockfish's best move.
- [ ] **17.4 Write three models** in `ml/movemodel/models.py`, each about 3 to 5 million parameters:
  - `ResNetPolicy`: residual CNN on 8×8 planes
  - `LSTMPolicy`: reads the last 16 moves plus the current board
  - `TransformerPolicy`: 64 square tokens, with a from-square by to-square output

  Mask illegal moves before the softmax.
- [ ] ✍️ **17.5 Write the training loop** in `ml/movemodel/train.py`: AdamW, warmup and cosine schedule, mixed precision, gradient clipping, validation every N steps, early stopping, and checkpoints with model, optimizer, scheduler, scaler, step and random state.
- [ ] **17.6 Test on a tiny set.** The model must reach nearly 100% accuracy on 1,000 positions. If it cannot, there is a bug.
- [ ] **17.7 Compare fairly.** Give each architecture the same data, a similar parameter count and the same training time, using 2 million positions. Then train only the best one on the full set. Run it overnight, or on Kaggle with checkpoints.
- [ ] **17.8 Evaluate** in `ml/movemodel/evaluate.py` on March 25 to 31, 2018 and on the recent month. Report top-1, top-3 and log loss for each rating group of 200 points, for all models including Maia-2 and Maia-3 (run locally, not shipped).
- [ ] **17.9 State what favors whom:**
  - Your model trains on March 2018, so the 2018 test favors you.
  - The recent month is closer to Maia-3's training data, so it favors Maia-3.
  - Maia-3 uses move history and blitz games. Report blitz and rapid separately.
- [ ] **17.10 Measure value, not only accuracy.** Compare the network's inner vector with your Phase 10 vector on the same blind similarity test. Use it only if it wins.
- [ ] **17.11 Optional: two GPUs.** Run one short DistributedDataParallel training on Kaggle and record the speedup.

## 7. Files
**New files**

- `ml/movemodel/encode.py`, `ml/movemodel/dataset.py`, `ml/movemodel/models.py`, `ml/movemodel/train.py`, `ml/movemodel/evaluate.py`
- `ml/movemodel/configs/resnet.yaml`, `ml/movemodel/configs/lstm.yaml`, `ml/movemodel/configs/transformer.yaml`
- `notebooks/kaggle_train.ipynb`
- `tests/ml/test_encode.py`, `tests/ml/test_models.py`, `tests/ml/test_checkpoint.py`
- `docs/results/move-model.md`

**Modified files:** `pyproject.toml` (`train` group)

**Generated artifacts:** `data/processed/movemodel/*.npy`, `artifacts/movemodel/<run>/`, MLflow runs

## 8. Constraints
- GPU: RTX 4050 with 6 GB. Use mixed precision. 16 GB RAM: use memory-mapped data.
- Windows: DataLoader workers use spawn, so protect the entry point.
- Do not write the training loop for the student. Provide interfaces, tests and review comments.
- Maia-3 (AGPL-3.0) is used only in the offline evaluation and never imported by chessdna.
- Do not add this model to the product.

## 9. Interfaces and data contracts
- encode_position(board: chess.Board) -> EncodedPosition; encode_move(move: chess.Move, turn: chess.Color) -> int; decode_move(index: int, board: chess.Board) -> chess.Move
- Every model: forward(planes, ratings, clock, history, legal_mask) -> logits with shape (batch, 4096)
- Checkpoint keys: model, optimizer, scheduler, scaler, step, rng, config, git_sha
- evaluate(model, split: str) -> DataFrame(rating_group, speed, n, top1, top3, log_loss)

## 10. Error handling
- NaN loss stops training and saves the batch for inspection.
- A checkpoint with a different config is refused.

## 11. Tests
- **Property:** decoding an encoded move gives the original move, for both colors.
- **Unit:** a position and its color-mirrored version have the same encoding.
- **Unit:** illegal moves get probability 0, and the rest add up to 1.
- **Restart test:** 200 steps in one run equal 100 steps, a restart and 100 more, within a small tolerance.
- **Sanity:** the starting loss is close to the log of the number of legal moves.
- **Leakage:** reuse the Phase 8 tests.
- **Failure scenario:** out of memory. Lower the batch size and use gradient accumulation.
- **Commands:** `uv run --group train pytest tests/ml`, `uv run --group train python -m ml.movemodel.train --config ml/movemodel/configs/resnet.yaml --max-steps 200`

Avoid these mistakes:

- Forgetting to flip the target move together with the board.
- Testing Maia on months it was trained on. Both test periods avoid this.
- A slow data loader that leaves the GPU idle. Watch `nvidia-smi`.
- Saving only model weights. Restarts then lose the optimizer state.
- Trying many settings on the test set.
- Training for hours on a laptop with blocked air vents. Watch the temperature.

## 12. Expected outputs
Encoded data, three tested models, equal-budget comparison, final training run and a report by rating group.

## 13. Acceptance criteria
- [ ] You wrote the training loop and can explain each line
- [ ] The tiny-set and restart tests pass
- [ ] Three architectures were compared under equal conditions
- [ ] Results by rating group include Maia-2, Maia-3 and baselines, on both test periods
- [ ] The report says what favors whom

## 14. Commands
    uv sync --group train
    uv run --group train pytest tests/ml
    uv run --group train python -m ml.movemodel.train --config ml/movemodel/configs/resnet.yaml --max-steps 200
    uv run --group train python -m ml.movemodel.evaluate --split test

## 15. Learning plan for this phase
**Understand first:** gradients and cross-entropy, training loops, CNN, LSTM and transformer, mixed precision and checkpoints.

**Problems I solve before you show me an answer:**

1. The loss does not go down. In which order do you search for the cause?
2. How do you compare three architectures fairly?
3. Your model loses to Maia. What can you still learn and report?

**Code I write (✍️):** task 17.5.

**Offer me these too:** one of the three models (17.4), move encoding (17.1).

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
