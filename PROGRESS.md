# Progress

**Current phase:** 0, Repository, tooling and CI foundation (not started)
**Next action:** paste the [Phase 0 prompt](docs/prompts/phase-00-repository-tooling-and-ci-foundation.md) into a new Claude Code session. It starts with teaching, not code
**Blocked by:** nothing
**Last updated:** 2026-12-29

## How to use this file

- Update it at the end of every work session. It takes two minutes.
- A phase is **done** only when every box under "Definition of Done" in [PROJECT_PLAN.md](PROJECT_PLAN.md) is checked. Code that exists but is not verified is **in progress**.
- Status words: `not started`, `in progress`, `done`, `dropped`.
- Write real hours. The estimates assume that AI writes most code, so writing more yourself takes longer. After Phase 2, correct the rest.

## Finished so far

| Item | Date |
|---|---|
| Project plan with 19 phases and one prompt per phase | 2026-12-29 |
| Architecture, decisions, learning, testing and README documents | 2026-12-29 |
| Stockfish speed test on this laptop, and samples of seven Lichess months | 2026-12-29 |

No application code exists yet.

## Phases

| Phase | Name | Status | Estimated hours | Real hours | Finished |
|---|---|---|---|---|---|
| 0 | Repository, tooling and CI | not started | 6 | | |
| 1 | Database schema | not started | 10 | | |
| 2 | Lichess import and API | not started | 12 | | |
| 3 | Stockfish workers | not started | 16 | | |
| 4 | Web viewer | not started | 14 | | |
| 5 | Board facts | not started | 20 | | |
| 6 | Grounded coach and what-if (**MVP**) | not started | 16 | | |
| 7 | Coach evaluation | not started | 16 | | |
| 8 | Offline data pipeline | not started | 14 | | |
| 9 | Motifs and context | not started | 18 | | |
| 10 | Habit memory and profile | not started | 12 | | |
| 11 | Blunder predictor | not started | 16 | | |
| 12 | Human realism (Maia-2) | not started | 6 | | |
| 13 | Accounts and privacy | not started | 12 | | |
| 14 | Deployment (**public beta**) | not started | 18 | | |
| 15 | Puzzle recommender | not started | 18 | | |
| 16 | Socratic agent | not started | 16 | | |
| 17 | Move model | not started | 28 | | |
| 18 | Beta and publication (**release**) | not started | 14 | | |
| | **Total** | | **282** | | |

## Milestones

| Milestone | After phase | Target | Reached |
|---|---|---|---|
| v0: my games in the API | 2 | Jan 19, 2027 | |
| MVP: checked explanation of a real blunder | 6 | Apr 20, 2027 | |
| Hallucination report | 7 | May 11, 2027 | |
| Public beta | 14 | Jul 20, 2027 | |
| Release | 18 | Aug 31, 2027 | |

Dates are a pace guide, not deadlines.

## Written by hand ✍️

You always write these yourself, because interviewers will ask about them. You may write anything else too.

- [ ] Database schema and first migration (tasks 1.1, 1.2, 1.5, 1.7)
- [ ] Job-claiming SQL (3.3)
- [ ] Hanging pieces, mobility and outposts (5.3, 5.4, 5.5)
- [ ] Claim oracle and uncovered mentions (7.2, 7.3)
- [ ] Time-based split and leakage tests (8.6, 8.7)
- [ ] NDCG function (15.6)
- [ ] PyTorch training loop (17.5)

**Also written by me**

| Date | Piece | What I learned |
|---|---|---|
| | | |

## Concepts to repeat

Questions I missed or answered vaguely. The assistant asks one or two of them at the start of each session. Remove a row after two good answers on different days.

| Added | Concept | Question | Good answers |
|---|---|---|---|
| | | | |

## Results

Fill in a value only after measuring it, and link the report. Never estimate here.

| Result | Phase | Value | Report |
|---|---|---|---|
| Games analyzed per minute | 3 | not measured | |
| False-claim rate, ChessDNA | 7 | not measured | |
| False-claim rate, plain LLM baseline | 7 | not measured | |
| Motif macro-F1 on puzzles | 9 | not measured | |
| Motif macro-F1 on 200 real mistakes | 9 | not measured | |
| Blunder predictor log loss, against logistic regression | 11 | not measured | |
| Blunder predictor calibration error | 11 | not measured | |
| 95th percentile latency under load | 14 | not measured | |
| NDCG@10: ranker, recent weakness, popularity | 15 | not measured | |
| Early-reveal rate of the Socratic coach | 16 | not measured | |
| Move-match rate, against Maia-2 and Maia-3 | 17 | not measured | |
| Active users | 18 | not measured | |

## Open questions

| Question | Answer needed in |
|---|---|
| Is there still a copy of `chessdna_schema.sql`? It disappeared from this folder on 2026-12-29 | Phase 1 |
| Which Groq model and which local model fit best? | Phase 6 |
| How many March 2018 players have enough analyzed games? | Phase 8 |
| Which AWS instance size is needed? | Phase 14 |

## Reminders

- Do not open an AWS account before Phase 14. The free plan ends after six months.
- Start inviting beta users right after Phase 14, not at the end.

## Session log

Newest first. One line per session.

| Date | Hours | What I did | What is next |
|---|---|---|---|
| 2026-12-29 | | Planned the project | Phase 0 |
