# Engineering decisions

Why ChessDNA is built the way it is. Each entry says what was chosen, what it costs, and what would change the decision.

**Status words**

- `planned`: chosen during planning, not yet tested by building it
- `confirmed`: built, and it worked
- `replaced`: changed later. Keep the entry and link to the new one

Everything is `planned` today. Longer notes on single decisions go into `docs/adr/`, starting in Phase 1.

## Overview

| ID | Decision | Phase | Status |
|---|---|---|---|
| [D-01](#d-01-the-llm-is-not-trusted) | The LLM is not trusted | 6 | planned |
| [D-02](#d-02-judge-truth-not-citations) | Judge truth, not citations | 7 | planned |
| [D-03](#d-03-own-board-facts-instead-of-engine-terms) | Own board facts instead of engine terms | 5 | planned |
| [D-04](#d-04-postgresql-is-the-only-source-of-truth) | PostgreSQL is the only source of truth | 3 | planned |
| [D-05](#d-05-redis-and-rq-for-background-jobs) | Redis and RQ for background jobs | 2 | planned |
| [D-06](#d-06-one-evaluation-per-position) | One evaluation per position | 1 | planned |
| [D-07](#d-07-fixed-nodes-one-thread-per-engine) | Fixed nodes, one thread per engine | 3 | planned |
| [D-08](#d-08-mistakes-measured-in-win-probability) | Mistakes measured in win probability | 3 | planned |
| [D-09](#d-09-python-312) | Python 3.12 | 0 | planned |
| [D-10](#d-10-maia-2-in-the-product-maia-3-only-for-comparison) | Maia-2 in the product, Maia-3 only for comparison | 12 | planned |
| [D-11](#d-11-march-2018-as-training-data) | March 2018 as training data | 8 | planned |
| [D-12](#d-12-split-by-time-sample-by-player) | Split by time, sample by player | 8 | planned |
| [D-13](#d-13-parquet-and-duckdb-for-training-data) | Parquet and DuckDB for training data | 8 | planned |
| [D-14](#d-14-a-rule-before-the-motif-classifier) | A rule before the motif classifier | 9 | planned |
| [D-15](#d-15-later-mistakes-as-relevance-labels) | Later mistakes as relevance labels | 15 | planned |
| [D-16](#d-16-exact-vector-search) | Exact vector search | 10 | planned |
| [D-17](#d-17-server-collects-facts-few-llm-calls) | Server collects facts, few LLM calls | 6, 16 | planned |
| [D-18](#d-18-code-controls-the-socratic-stages) | Code controls the Socratic stages | 16 | planned |
| [D-19](#d-19-lichess-login-and-jwt-cookies) | Lichess login and JWT cookies | 13 | planned |
| [D-20](#d-20-one-server) | One server | 14 | planned |
| [D-21](#d-21-gpl-30-license) | GPL-3.0 license | 0 | planned |
| [D-22](#d-22-guided-building-the-owner-solves-the-problems) | Guided building, the owner solves the problems | all | planned |

[Not included on purpose](#not-included-on-purpose) · [Template](#template-for-new-decisions)

---

## Grounding and evaluation

### D-01: The LLM is not trusted

- **Problem:** language models do not calculate chess. They invent reasons that sound right.
- **Decision:** code computes facts first. The LLM may only phrase them, and must list each chess statement as a typed claim. Code checks each claim before the user sees it.
- **Alternatives:** send FEN and engine lines and hope. Ask a second LLM to judge. Search the text for errors.
- **Cost:** the coach can only talk about things that have a fact kind. Explanations may sound narrower.
- **Reconsider if:** never for the check itself. Add more fact kinds when users miss something.

### D-02: Judge truth, not citations

- **Problem:** the first idea was "a claim without a fact ID is a hallucination". The plain LLM baseline never receives IDs, so it would fail every time, whatever it said.
- **Decision:** both systems return the same typed claims. One oracle recomputes the truth from the board and the engine result, and ignores IDs.
- **Alternatives:** the fact-ID rule. An LLM as judge.
- **Cost:** more work, and the oracle needs a sample labeled by people to be trusted.
- **Reconsider if:** never. This decision makes the headline result believable.

### D-03: Own board facts instead of engine terms

- **Problem:** the coach needs reasons such as king safety or mobility.
- **Decision:** write exact definitions and compute them with python-chess.
- **Alternatives:** read such values from Stockfish. Modern Stockfish evaluates with a neural network and has no such terms to read.
- **Cost:** each definition must be written, tested and defended.
- **Reconsider if:** a definition proves misleading. Then remove that fact kind.

## Backend

### D-04: PostgreSQL is the only source of truth

- **Problem:** if job state lived only in a queue, losing the queue would lose work.
- **Decision:** job state is a row in Postgres. Redis carries only the job ID. A command rebuilds the queue from Postgres.
- **Alternatives:** trust the queue's own status.
- **Cost:** a little more code to claim jobs safely.
- **Reconsider if:** never.

### D-05: Redis and RQ for background jobs

- **Problem:** Stockfish needs minutes per import, far too long for a web request.
- **Decision:** RQ workers with Redis, split into three queues.
- **Alternatives:** Celery has more features and more setup. A Postgres-only queue needs one service less.
- **Cost:** one more service. RQ's default worker uses `fork`, so it runs only in Linux containers, not directly on Windows.
- **Honest note:** Postgres alone would be enough. Redis was chosen partly to learn task queues, and it also serves rate limits and caching.
- **Reconsider if:** Redis causes more work than it saves.

### D-06: One evaluation per position

- **Problem:** many games share opening positions.
- **Decision:** store evaluations by position (`epd`) and engine setting, not by game.
- **Alternatives:** one evaluation per game and move.
- **Cost:** repetitions and the fifty-move rule are ignored.
- **Reconsider if:** wrong verdicts in drawn endgames turn up in practice.

### D-07: Fixed nodes, one thread per engine

- **Problem:** a time limit gives different results on a busy machine.
- **Decision:** 200,000 nodes, 3 lines, one thread, and several engines in parallel. What-if uses 1,000,000 nodes.
- **Evidence:** on this laptop, 6 workers reached about 12 positions per second in a test with four positions. Depth was 14 to 15.
- **Alternatives:** fixed time, fixed depth, one engine with many threads.
- **Cost:** weaker than a long search. Phase 3 checks how often 2,000,000 nodes change the verdict.
- **Reconsider if:** that check shows many changed verdicts.

### D-08: Mistakes measured in win probability

- **Problem:** losing 3 pawns' worth of evaluation matters at 0.0, but hardly at +9.
- **Decision:** convert centipawns to win probability with the published Lichess formula. Drops of 0.05, 0.10 and 0.15 are an inaccuracy, a mistake and a blunder.
- **Alternatives:** fixed centipawn limits.
- **Cost:** one formula for all ratings, although a 1000-rated player wins +3 less often than a master. Mate scores are simplified to 1.0 or 0.0, while Lichess treats them separately.
- **Reconsider if:** users find the labels unfair at low ratings.

### D-09: Python 3.12

- **Problem:** the laptop has Python 3.14, but Maia-2 supports only 3.10 to 3.12.
- **Decision:** pin 3.12 with uv for the whole project.
- **Alternatives:** two Python versions in two services.
- **Cost:** no features from newer versions.
- **Reconsider if:** Maia-2 is removed or updated.

## Data and machine learning

### D-10: Maia-2 in the product, Maia-3 only for comparison

- **Problem:** the coach needs to know what humans play. Maia-3 is more accurate, but its license is AGPL-3.0, not MIT.
- **Decision:** ship Maia-2 (MIT). Use Maia-3 only in private benchmarks.
- **Alternatives:** Maia-3 in the product. AGPL terms would then apply to the combined service.
- **Cost:** lower accuracy. The Maia-3 paper reports 52.0% for Maia-2 and up to 57.1% for Maia-3.
- **Reconsider if:** you are happy to follow the AGPL terms.

### D-11: March 2018 as training data

- **Problem:** testing Maia on games it was trained on would be unfair to every other model.
- **Decision:** use March 2018. Maia-2 was trained on May 2018 to November 2023, Maia-3 on January 2023 to July 2025. Add a second test set from after July 2025.
- **Alternatives:** April 2017, where rapid games are labeled "Classical". December 2019, which Maia-2 skipped but which is larger.
- **Cost:** play and ratings have changed since 2018. The second test set shows how much this matters.
- **Reconsider if:** results on recent games are much worse.

### D-12: Split by time, sample by player

- **Problem:** random splits let a model learn from the future. Random game samples cut player histories apart.
- **Decision:** March 1 to 20 for training, 21 to 24 for calibration, 25 to 31 for testing. Sample players and keep all their games. Reserve 10% of players for testing only.
- **Alternatives:** random split, cross-validation.
- **Cost:** only one test period. Scores will look worse than with a random split, but they are more honest.
- **Reconsider if:** never for the time rule.

### D-13: Parquet and DuckDB for training data

- **Problem:** training scans millions of rows but needs few columns. The product database serves small lookups.
- **Decision:** keep training data in Parquet files and query them with DuckDB.
- **Alternatives:** Postgres for everything, Spark.
- **Cost:** two storage systems.
- **Reconsider if:** data no longer fits on one laptop.

### D-14: A rule before the motif classifier

- **Problem:** every puzzle contains a tactic, so the classifier never learns "there is none".
- **Decision:** first check whether the best move is clearly better than the second-best (by 0.15 win probability) or forces mate. Only then ask the classifier.
- **Alternatives:** add quiet positions as an extra class.
- **Cost:** tactics with two good solutions are missed.
- **Reconsider if:** the 200 hand-labeled mistakes show many misses.

### D-15: Later mistakes as relevance labels

- **Problem:** Lichess does not publish which player solved which puzzle.
- **Decision:** a puzzle is relevant if it trains a motif the player gets wrong *after* the prediction date. Compare with popularity *and* with a simple recent-weakness rule.
- **Alternatives:** wait for real attempts in the app, which would take far too long with 10 users.
- **Cost:** this measures targeting, not improvement. Labels also depend on the motif classifier.
- **Reconsider if:** thousands of real attempts exist.

### D-16: Exact vector search

- **Problem:** find similar past mistakes of one user.
- **Decision:** compare with all of the user's mistakes, without an index.
- **Alternatives:** an HNSW index, which is faster on large data but only approximate.
- **Cost:** search time grows with the number of mistakes.
- **Reconsider if:** measured search time passes 50 ms.

## Coach

### D-17: Server collects facts, few LLM calls

- **Problem:** Groq's free tier allows 10 requests a minute and 100 a day per model. An agent that looks things up freely needs several requests per answer.
- **Decision:** the server prepares all facts. One call per turn, two at most.
- **Alternatives:** a free agent loop, a paid plan, or only a local model.
- **Cost:** less flexible answers.
- **Reconsider if:** the quota grows, or logs show questions that need more tools.

### D-18: Code controls the Socratic stages

- **Problem:** an LLM told to hide the answer will sometimes reveal it.
- **Decision:** a state machine decides when to ask, hint and reveal. The best move is not in the prompt before the reveal.
- **Alternatives:** let the LLM lead the conversation.
- **Cost:** conversations feel more structured.
- **Reconsider if:** never for the reveal rule.

## Product and operations

### D-19: Lichess login and JWT cookies

- **Problem:** users must prove that a Lichess account is theirs.
- **Decision:** OAuth2 with PKCE, then a signed JWT in an `HttpOnly` cookie, with a `session_version` for logout.
- **Alternatives:** server-side sessions are equally good and simpler to revoke. Passwords would add risk.
- **Cost:** each request needs a database read to check `session_version`.
- **Honest note:** JWT was chosen partly to learn it.
- **Reconsider if:** users without a Lichess account matter.

### D-20: One server

- **Problem:** host about 10 to 50 users for free.
- **Decision:** the same Docker Compose stack on one EC2 instance, with daily backups.
- **Alternatives:** RDS, ECS, Kubernetes.
- **Cost:** short outages during updates, and manual recovery if the machine fails.
- **Reconsider if:** load tests show that one machine is not enough.

### D-21: GPL-3.0 license

- **Problem:** the Lichess board component, chessground, is licensed under GPL-3.0 or later. python-chess and Stockfish are GPL as well.
- **Decision:** publish ChessDNA under GPL-3.0.
- **Alternatives:** a different board library and a more permissive license.
- **Cost:** anyone who distributes a changed version must publish its source.
- **Reconsider if:** those components are replaced.

### D-22: Guided building, the owner solves the problems

- **Problem:** typing everything takes too long. Only reviewing teaches too little.
- **Decision:** the assistant teaches first, presents problems instead of solutions, and gives hints step by step. The owner solves the engineering problems and may write any piece. Seven core pieces are always written by the owner, and routine code by the assistant.
- **Alternatives:** AI builds each phase in one go. The owner writes everything.
- **Cost:** slower than the hour estimates, which assume that AI writes most code.
- **Reconsider if:** phases take so long that the project stalls. Then hand over more routine code, not the problems.

---

## Not included on purpose

| Technology | Why not | Would make sense when |
|---|---|---|
| RAG over documents | Facts come from the board, not from text | The coach should quote opening books |
| LLM fine-tuning | No measured problem that it would solve | Evaluation shows a style or format problem |
| LangChain or similar | One or two calls per turn need no framework | Many tools and complex flows |
| Microservices | One developer, one product | Several teams |
| Kubernetes | One server is enough | Several servers. Until then, an optional lab |
| Table partitioning | About 150,000 position rows are expected | Tens of millions of rows |
| Vector index | A few thousand rows per user | Search takes over 50 ms |
| A/B testing | 10 users cannot show a realistic difference | Hundreds of active users |
| WebSockets | Polling every 2 seconds is enough | Users need instant updates |

## Template for new decisions

Copy this, use the next number, and add a row to the overview.

```markdown
### D-XX: Short title

- **Problem:** what forces a choice?
- **Decision:** what did I choose?
- **Evidence:** measurement or source, if there is one
- **Alternatives:** what else was realistic?
- **Cost:** what gets worse?
- **Reconsider if:** which observation would change my mind?
```
