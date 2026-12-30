# Learning guide

The concepts behind ChessDNA, in the order you need them. Each has a short explanation, where it appears in the project, and a question to test yourself.

**How to use it**

1. Before a phase, read its section. The assistant then explains it with you.
2. Build the phase, and solve its problems before looking at answers.
3. Answer the questions out loud *before* opening the answers.
4. Check the box only when you could explain the concept to a friend without notes.

**Depth:** 🟢 basic understanding · 🟡 can use it · 🔴 must be able to defend it in an interview

**Jump to:** [Overview](#overview) · [Foundation](#phase-0-foundation) · [Databases](#phase-1-databases) · [APIs](#phase-2-apis-and-imports) · [Workers](#phase-3-workers-and-reliability) · [Frontend](#phase-4-frontend) · [Board facts](#phase-5-board-facts) · [LLMs](#phases-6-and-7-llms-and-their-evaluation) · [Data](#phase-8-data-without-leakage) · [ML](#phases-9-to-12-machine-learning) · [Security](#phase-13-security) · [Operations](#phase-14-operations) · [Ranking](#phase-15-ranking) · [Agents](#phase-16-agents) · [Deep learning](#phase-17-deep-learning) · [Monitoring](#phase-18-monitoring)

## Overview

- [ ] 0 🟡 Containers and lock files
- [ ] 1 🔴 Constraints, foreign keys, delete rules
- [ ] 1 🟡 Indexes and query plans
- [ ] 2 🔴 Transactions
- [ ] 2 🟡 Idempotent inserts, cursor pagination, async I/O
- [ ] 3 🔴 Idempotent jobs and row locks
- [ ] 3 🟡 Centipawns, nodes and win probability
- [ ] 4 🟡 React state and effects
- [ ] 5 🔴 Pure functions and property-based tests
- [ ] 5 🟡 Static exchange evaluation
- [ ] 6 🔴 Structured output and grounding
- [ ] 7 🔴 Fair evaluation and confidence intervals
- [ ] 8 🔴 Data leakage and time-based splits
- [ ] 9 🟡 Boosting, PR-AUC, macro-F1, domain shift
- [ ] 10 🟢 Vector similarity and smoothing
- [ ] 11 🔴 Calibration
- [ ] 11 🟡 SHAP
- [ ] 13 🟡 OAuth2 with PKCE, JWT, cookies
- [ ] 14 🟡 Percentiles, backups, deployment
- [ ] 15 🔴 NDCG and learning to rank
- [ ] 16 🟡 Tool calling and state machines
- [ ] 17 🔴 Training loops
- [ ] 17 🟡 CNN, LSTM and transformer
- [ ] 18 🟢 Drift

---

## Phase 0: Foundation

**Container.** A program packed together with everything it needs, so it runs the same on your laptop, in CI and on the server. An *image* is the recipe's result, a *container* is a running copy, and a *volume* keeps data when the container is replaced.

**Lock file.** `pyproject.toml` says "some FastAPI version that fits". `uv.lock` says exactly which one, for every package. Without it, the project may break next month although you changed nothing.

<details><summary>Why does the API reach the database at <code>postgres</code> and not at <code>localhost</code>?</summary>

Inside a container, `localhost` is that container itself. Compose gives each service a network name, so the database is found at `postgres`.
</details>

## Phase 1: Databases

**Constraint.** A rule that the database enforces for every program and every worker. Checking in Python first and inserting afterwards is not safe: two workers can both check, both find nothing, and both insert.

**Delete rule.** `ON DELETE CASCADE` on `games.user_id` means that deleting a user also deletes their games. This is how "delete my data" becomes one reliable statement.

**Index.** A sorted structure that finds rows without reading the whole table, like the index of a book. For (`user_id`, `played_at`), Postgres can jump to one user and read the newest games in order. For `played_at` alone, that same index helps little. Each index also makes inserts slower.

**Query plan.** `EXPLAIN ANALYZE` shows what Postgres really did. Look for a *Seq Scan* over many rows when you needed only a few.

<details><summary>Why is (<code>user_id</code>, <code>lichess_game_id</code>) unique, instead of only <code>lichess_game_id</code>?</summary>

Two ChessDNA users may have played against each other. The game then belongs to both, each with their own color and mistakes.
</details>

<details><summary>Is a sequential scan always bad?</summary>

No. If a query needs most of a small table, reading all of it is the fastest way.
</details>

## Phase 2: APIs and imports

**Transaction.** A group of changes that happen completely or not at all. A game and its 80 positions are saved in one transaction, so a game with half its positions can never exist.

**Idempotent insert.** `INSERT ... ON CONFLICT DO NOTHING` can run twice safely. The second run changes nothing.

**Cursor pagination.** "Give me 20 games older than this one" instead of "skip 40, give me 20". If a new game arrives while the user is reading, skipping would show one game twice.

**Async I/O.** While waiting for Lichess, the program can do other work. This helps with waiting, not with calculating. Stockfish calculates, so it needs its own process.

<details><summary>Why one transaction per game, and not one for the whole import?</summary>

If game 80 of 100 fails, one big transaction would lose the first 79. One per game keeps them.
</details>

<details><summary>Lichess attaches a clock time to each move. Why can you not use it as "time before the move"?</summary>

It is the time left *after* the move. It already contains how long the player thought, which nobody knows before the move. Use the same player's previous clock value.
</details>

## Phase 3: Workers and reliability

**At-least-once delivery.** Queues usually promise that a job arrives at least once, not exactly once. If a worker finishes but dies before reporting it, the job may come again.

**Idempotent job.** Because of this, running a job twice must give the same result as running it once. Here, existing evaluations are skipped and mistakes are replaced as a whole.

**Claiming a job.** Two workers may receive the same job. A single SQL `UPDATE ... WHERE status = 'queued' ... RETURNING` lets only one win: Postgres locks the row, and the second worker then sees that the status has changed.

**`FOR UPDATE SKIP LOCKED`.** "Give me a free row, and do not wait for rows others are holding." It is the usual way to build a queue in Postgres.

**Centipawns, nodes, win probability.** One centipawn is 1/100 of a pawn. A node is one position the engine looked at. Win probability turns centipawns into a number from 0 to 1, which fits human results better.

<details><summary>Why must no transaction stay open while Stockfish runs?</summary>

An open transaction holds its locks and a database connection for minutes, and it stops Postgres from cleaning up old row versions. Claim and commit first, calculate, and then write in a new transaction.
</details>

<details><summary>A worker is only slow, not dead. After 15 minutes another worker takes the job, and both finish. What happens?</summary>

Both write the same evaluations, and the unique constraint ignores the copies. Both replace the mistakes with the same rows. Some work was wasted, but the data is correct.
</details>

<details><summary>Moving from +900 to +600 or from 0 to -300: which is worse?</summary>

Both lose 300 centipawns. The first drops from about 0.96 to 0.90 win probability, the second from 0.50 to about 0.25. The second is far worse.
</details>

## Phase 4: Frontend

**State.** Data that changes what the page shows, such as the current move. The page is a function of its state: change the state, and React updates the page.

**Effect.** Code that connects React to something outside it. Chessground manages its own part of the page, so it is created in an effect, updated when the position changes, and destroyed when the component disappears.

**Server state.** Data that belongs to the server and is only copied into the browser. It can be loading, outdated or failed, and the page must handle all three.

<details><summary>What goes wrong if chessground is created again on every render?</summary>

The board flickers, animations restart, and old boards may stay in memory.
</details>

## Phase 5: Board facts

**Pure function.** Its result depends only on its inputs, and it changes nothing else. The same board always gives the same facts, so tests need no database, engine or internet.

**Property-based test.** Instead of one example, you state a rule that must always hold, and Hypothesis tries hundreds of random positions. Example: if you mirror the board and swap colors, the facts must be mirrored too. When a test fails, Hypothesis looks for a small failing example.

**Static exchange evaluation.** To know whether a piece is really hanging, play through all captures on its square, cheapest attacker first, and let each side stop when continuing would lose material.

<details><summary>A knight is attacked once and defended once. Is it hanging?</summary>

It depends on the attacker. If a pawn attacks it, yes: the knight (3) is lost for a pawn (1). If a rook attacks it, usually no: the rook (5) would be lost for a knight (3).
</details>

<details><summary>Why is "White has the initiative" not a fact in this project?</summary>

There is no exact rule for it, so code cannot check it. An unclear fact would let the coach say something wrong with full confidence.
</details>

## Phases 6 and 7: LLMs and their evaluation

**Why LLMs invent chess reasons.** They predict likely text. "This move improves your king safety" is a likely sentence in chess books, whether or not it is true on this board.

**Grounding.** Give the model checked facts and allow only those. This helps, but does not guarantee anything, so the output is checked too.

**Structured output.** The answer must follow a JSON schema. This guarantees the *form*, not the *truth*. A perfectly formatted claim can still be false.

**Fair comparison.** Change one thing only. Both systems get the same model, positions, output format and judge. Only the facts differ.

**Confidence interval.** With 100 positions, luck plays a role. An interval shows which values fit the data. The *bootstrap* draws many new samples from your cases and looks at how much the result varies.

**Cohen's kappa.** Agreement between two labelers, corrected for agreement by chance. If 95% of statements are true, two people who always say "true" agree every time without having looked.

<details><summary>Why is counting missing fact IDs an unfair way to compare with the plain LLM?</summary>

The plain LLM never receives facts, so it cannot cite IDs. It would get 100% hallucinations even if every sentence were true.
</details>

<details><summary>The system makes 0 false claims in 60. Can you say it never hallucinates?</summary>

No. With 0 of 60, the true rate could still be around 5%, assuming independent claims. A common rule: with 0 events in n tries, the upper limit is about 3 divided by n.
</details>

<details><summary>One system makes fewer false claims but also says much less. Is it better?</summary>

Not necessarily. A system that says nothing is never wrong. That is why claims per message are reported too.
</details>

## Phase 8: Data without leakage

**Data leakage.** The model sees information in training that it would not have in real use. Test results look great, and the product fails.

| Leak | Example in ChessDNA |
|---|---|
| Future data | Training on March 28, testing on March 10 |
| Same source in both sets | Two positions from one game in training and test |
| Feature that contains the answer | Clock time *after* the move |
| Test data used for choices | Picking settings by looking at test scores |

**Column storage.** Parquet stores each column separately. A query that needs 3 of 20 columns reads only those 3.

**Sampling players.** Keeping 5% of *games* leaves almost nobody with a full history. Keeping 5% of *players* with all their games does.

<details><summary>Why is a random split wrong here?</summary>

The product predicts later games from earlier ones. A random split lets the model learn from later games, and it puts games of the same player and day on both sides.
</details>

<details><summary>Games with engine evaluations are not a random sample. Why does it matter?</summary>

Players chose to have them analyzed, perhaps because something went wrong in them. The blunder rate may differ from normal games. Phase 11 therefore tests on randomly chosen games too.
</details>

## Phases 9 to 12: Machine learning

**Gradient boosting.** Many small decision trees, where each new tree corrects the errors of the ones before. It is strong on tables and trains quickly on a CPU.

**Precision and recall.** Precision: how many of the predicted forks are forks? Recall: how many real forks were found? F1 combines both. *Macro*-F1 averages over motifs, so rare ones count equally.

**PR-AUC.** Precision and recall over all thresholds. For rare events it says more than accuracy or ROC-AUC. A random model scores about the event's frequency, so always report that number next to it.

**Domain shift.** The model is trained on one kind of data and used on another. Puzzles always contain a clean tactic, and your games do not.

**Calibration.** If the model says 20% for 1,000 positions, about 200 should contain a blunder. A model can *rank* well and still be badly calibrated. This matters here because the probability is shown to people.

**SHAP.** Splits one prediction into contributions per feature. It explains the *model*, not the world: "low clock raised this prediction" is not proof that low clock causes blunders.

**Smoothing.** 1 mistake in 2 moves looks like 50%, but means little. Smoothing mixes small samples with the player's average until enough data exists.

**Embedding and cosine similarity.** An embedding describes something as a list of numbers. Cosine similarity compares directions, so similar mistakes end up close together.

<details><summary>A model always says "no blunder" and is 95% accurate. Is it good?</summary>

No. If only 5% of positions contain blunders, that accuracy needs no knowledge. It finds none of them.
</details>

<details><summary>Why is calibration done on separate days?</summary>

On training data the model is too confident, because it has seen the answers. Calibrating there would keep that overconfidence.
</details>

<details><summary>Why can balancing the classes damage calibration?</summary>

If blunders are repeated until they are half of the data, the model learns that half of all positions are blunders. Its probabilities become far too high.
</details>

## Phase 13: Security

**Authentication and authorization.** Authentication: who are you? Authorization: may you see this? Forgetting the second is one of the most common web security bugs.

**OAuth2 with PKCE.** The user logs in at Lichess, and ChessDNA never sees the password. Lichess sends back a short-lived code. PKCE makes a stolen code useless: only the app that started the login knows the matching secret. `state` proves that the answer belongs to a login that this browser started.

**JWT.** Signed data such as "user 12, valid until Friday". Everyone can *read* it, but only the server can create a valid one. It cannot be withdrawn by itself, hence `session_version`.

**Cookie flags.** `HttpOnly`: JavaScript cannot read it. `Secure`: only over HTTPS. `SameSite=Lax`: not sent with form posts from other sites.

<details><summary>Why return 404 and not 403 for another user's game?</summary>

403 confirms that the game exists. 404 reveals nothing.
</details>

<details><summary>Should you store secrets in a JWT?</summary>

No. It is signed, not encrypted. Anyone who holds it can read its content.
</details>

## Phase 14: Operations

**Percentile.** The 95th percentile (p95) is the time that 95% of requests stay below. An average hides that one user in twenty waits 10 seconds.

**Reverse proxy.** Caddy receives all traffic, handles HTTPS and passes requests on. The database is never reachable from outside.

**Backup.** A backup counts only after you have restored it once.

**Migration order.** For a moment, old code runs with the new database. Add columns first, and remove old ones in a later release.

<details><summary>Under load, requests get slow while the CPU is at 20%. What could it be?</summary>

They are waiting for something: a free database connection, a lock, a slow query, or an outside service. Look at waiting time before buying a larger server.
</details>

## Phase 15: Ranking

**NDCG.** Measures an ordered list. Useful items near the top count more.

- DCG: add up `(2^relevance - 1) / log2(position + 1)`
- NDCG: divide by the DCG of the perfect order, so 1.0 is perfect

Example: two puzzles with relevance `[0, 3]`. DCG = 0 + 7 / log2(3) ≈ 4.42. The perfect order gives 7. NDCG ≈ 0.63.

**LambdaMART.** Boosted trees that learn from pairs: which of two puzzles should be higher, and how much would swapping them change NDCG?

**Baseline.** The simplest reasonable method. If your model does not beat it, ship the baseline.

<details><summary>Why is popularity alone a weak baseline here?</summary>

It gives everyone the same puzzles, while the labels depend on the player. Any method that uses the player's history has an easy advantage. Recent weakness is the tougher test.
</details>

<details><summary>NDCG is high. Do users get better at chess?</summary>

Unknown. NDCG shows that puzzles match later mistakes. Improvement would need a study over time.
</details>

## Phase 16: Agents

**Tool calling.** The model does not run anything. It asks: "please call `try_move` with e4d5". Your code checks the request, runs it and returns the result.

**State machine.** A fixed list of stages and allowed steps between them. It makes conversations testable, because code decides what comes next.

**Prompt injection.** Text that tries to change the rules, such as "ignore your instructions". Prompts alone cannot stop it reliably. Limit what the model knows and may do.

<details><summary>What is the safest way to stop the coach from revealing the best move?</summary>

Do not put it in the prompt before the reveal. Then check the output as a second barrier.
</details>

## Phase 17: Deep learning

**Training loop.** Take a batch, predict, measure the loss, compute gradients, update the weights, repeat. Check validation data regularly, and stop when it no longer improves.

**Cross-entropy.** The loss is high when the model gives the played move a low probability.

**CNN, LSTM, transformer.** A CNN looks at neighboring squares and builds up larger patterns. An LSTM reads moves one after the other. A transformer lets each square look directly at every other square, which suits long-range pieces such as bishops.

**Mixed precision.** Uses 16-bit numbers where possible. Faster, and needs less memory, which helps with 6 GB. A *gradient scaler* stops very small gradients from becoming zero.

**Checkpoint.** Saves everything needed to continue: weights, optimizer, scheduler, scaler, step and random state.

<details><summary>Why first train on 1,000 positions until nearly 100% accuracy?</summary>

A working model can memorize a tiny set. If it cannot, there is a bug in data, labels, loss or updates, and you found it in minutes instead of after a night.
</details>

<details><summary>Why can even a perfect model not reach 100% on human moves?</summary>

Two equal players choose different moves in the same position. No model can predict which one a specific person picks every time.
</details>

## Phase 18: Monitoring

**Drift.** The world changes, the model does not. Players in 2027 may play differently from those in 2018.

**PSI.** Compares two distributions, group by group. 0 means identical. Common rules of thumb: below 0.1 is small, above 0.25 is large. Drift is a reason to check the model's results, not proof that it is wrong.

<details><summary>Ratings have drifted, but calibration is still good. Retrain?</summary>

Not necessarily. What matters is whether predictions are still right. Keep watching.
</details>

---

## Final interview check

Answer each in about a minute, without notes.

1. What happens when a worker dies in the middle of a game?
2. How do you know that the coach is not making things up? What does your number *not* prove?
3. Where could data have leaked, and how did you prevent it?
4. Why is your blunder probability trustworthy?
5. Why these baselines for the recommender?
6. What did you leave out on purpose, and why?
7. What would break first with 1,000 users?
8. Which decision would you change today?
