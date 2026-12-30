# Testing strategy

**Status: planned.** No tests exist yet. Each phase adds the tests listed for it in [PROJECT_PLAN.md](../PROJECT_PLAN.md). This document says which kinds of tests exist, what they protect, and how to run them.

**Contents:** [Principles](#principles) · [Test types](#test-types) · [What must never break](#what-must-never-break) · [Running tests](#running-tests) · [Test data](#test-data) · [ML tests](#testing-machine-learning) · [Coach tests](#testing-the-coach) · [CI](#continuous-integration) · [By phase](#tests-by-phase) · [Manual review](#manual-review-of-each-phase)

## Principles

1. **Test behavior, not implementation.** A good test survives a rewrite of the function.
2. **Use a real Postgres.** Constraints, locks and JSON behave differently elsewhere.
3. **Never call Lichess, Groq or AWS in automated tests.** Use saved answers and fakes.
4. **A test must be able to fail.** Break the code on purpose once and watch it turn red.
5. **Every bug gets a test** before it is fixed.
6. **Expected values need a person.** If AI writes both the code and the expected result, both can share one mistake. Check the golden positions yourself.

## Test types

| Type | Question it answers | Tools | Folder |
|---|---|---|---|
| Unit | Does this function give the right result? | pytest | `tests/unit/` |
| Property | Does this rule hold for hundreds of random inputs? | Hypothesis | `tests/property/` |
| Integration | Does it work with real Postgres and Redis? | pytest, Compose | `tests/integration/` |
| Contract | Does the API keep its promises, including access rules? | pytest, OpenAPI | `tests/contract/` |
| ML | Is there leakage, and is the model still good enough? | pytest | `tests/ml/` |
| Frontend unit | Does this component show the right thing? | Vitest | `web/tests/unit/` |
| End-to-end | Can a user finish the main task? | Playwright | `web/tests/e2e/` |
| Coach evaluation | How often is the coach wrong? | Own runner | `evals/coach/` |
| Load | How many users can it handle? | Locust | `load/` |

Most tests should be unit and property tests, since they are fast and point to the exact problem. End-to-end tests are slow, so keep only a few for the main journeys.

## What must never break

These rules protect users and results. Each needs at least one test that fails when the rule is broken.

| # | Rule | Test | Phase |
|---|---|---|---|
| 1 | Importing twice creates no duplicates | `tests/integration/test_importer.py` | 2 |
| 2 | `clock_before_ms` never contains the time spent on the current move | `tests/unit/test_parser.py` | 2 |
| 3 | White's and Black's win probabilities add up to 1 | `tests/property/test_scoring_properties.py` | 3 |
| 4 | Two workers cannot both claim one job | `tests/integration/test_analysis_jobs.py` | 3 |
| 5 | An interrupted analysis finishes later with the same result | `tests/integration/test_analysis_jobs.py` | 3 |
| 6 | Mirroring a board mirrors all facts | `tests/property/test_fact_invariants.py` | 5 |
| 7 | A false claim never reaches the user as checked | `tests/unit/coach/test_service.py` | 6 |
| 8 | If the LLM fails, the user still gets an answer | `tests/unit/coach/test_service.py` | 6 |
| 9 | The oracle recognizes a real fact cited for a false claim | `tests/unit/evals/test_oracle.py` | 7 |
| 10 | No game and no future data crosses a split | `tests/ml/test_leakage.py` | 8 |
| 11 | Changing the played move does not change blunder features | `tests/unit/blunder/test_features.py` | 11 |
| 12 | No user can read another user's data | `tests/contract/test_authorization.py` | 13 |
| 13 | Deleting an account removes all its rows | `tests/integration/test_delete_user.py` | 13 |
| 14 | The coach does not reveal the move before `reveal` | `tests/unit/coach/test_leaks.py` | 16 |

## Running tests

These commands work once the named phase is finished.

| What | Command | From phase |
|---|---|---|
| Lint, format, types | `uv run ruff check . ; uv run ruff format --check . ; uv run mypy src` | 0 |
| Start services | `docker compose up -d --wait postgres redis` | 0 |
| All standard Python tests | `uv run pytest` | 0 |
| Only fast tests | `uv run pytest tests/unit tests/property` | 3 |
| One test, with output | `uv run pytest tests/unit/test_parser.py -k clock -s` | 2 |
| Real Stockfish | `docker compose exec worker-analysis pytest -m engine` | 3 |
| Real Maia-2 | `docker compose exec worker-analysis pytest -m maia` | 12 |
| ML tests | `uv run --group ml pytest tests/ml` | 8 |
| Frontend | `npm --prefix web run lint ; npm --prefix web run test` | 4 |
| Browser tests | `npm --prefix web run e2e` | 4 |
| Load test | `uv run locust -f load/locustfile.py --headless -u 50 -r 5 -t 3m` | 14 |

**Markers.** Slow tests, or tests with special needs, are marked `engine` or `maia`. The standard run skips them, and they run in the worker container. ML tests need the `ml` packages, so they run separately.

## Test data

| Data | Where | Rule |
|---|---|---|
| Lichess answers | `tests/fixtures/lichess/` | Real games with replaced usernames |
| Golden fact positions | `tests/fixtures/facts/golden.json` | 40 positions, checked by a person |
| Small PGN file | `tests/fixtures/pgn/mini.pgn` | 30 games that cover every filter |
| Evaluation cases | `evals/coach/cases.jsonl` | Frozen. 20 for tuning, 100 for testing |
| Labeled claims | `tests/fixtures/evals/labeled_claims.jsonl` | 60 claims, labeled by a person |
| ML gate sample | `tests/fixtures/ml/` | Small fixed sample |

**Fakes**

- **Engine:** returns planned results and can crash at a chosen position.
- **LLM:** returns planned answers, including invalid JSON, timeouts and false claims.
- **Clock:** a 60-second wait takes no real time.
- **Lichess login:** a small local server.

Each integration test runs in a transaction that is undone afterwards. Tests that need several connections, such as the two-worker test, use real commits and clean up after themselves.

## Testing machine learning

Normal tests ask "is it correct?". Models also need "is it honest?" and "is it good enough?".

| Test | How | Finds |
|---|---|---|
| Split test | Compare game IDs, dates and players across splits | Leakage |
| Future test | Change everything after the prediction moment. Features must not change | Hidden future data |
| Shuffle test | Train with shuffled labels. Scores must fall to chance | Leakage through features |
| Same-features test | Compute features from Parquet and from Postgres | Training and product drifting apart |
| Tiny-set test | Train on 1,000 examples until nearly perfect | Broken training code |
| Restart test | Continue from a checkpoint and compare | Incomplete checkpoints |
| Baseline gate | Compare with a simple method on a fixed sample | A model that became worse |

**Reporting rules**

- Always show a baseline, the number of examples and a confidence interval.
- Look at the test set once per finished model, not while tuning.
- Report bad results too.

## Testing the coach

LLM answers vary, so one example proves little. There are three levels.

| Level | When | Uses a real LLM? | Checks |
|---|---|---|---|
| 1. Code around the LLM | Every push | No | Verifier, retry, fallback, stages, leaks |
| 2. Saved answers | Every push | No | The oracle still gives the same verdicts |
| 3. Full evaluation | When prompt or model changes | Yes | False-claim rate against the baseline |

Level 3 is run by hand, because the free tier allows 100 requests a day per model. A full comparison needs about 200, so it takes several days and can be paused.

**The oracle is tested too.** People label a sample without knowing which system wrote it. The report states how often oracle and people disagree.

## Continuous integration

| Job | Runs | Blocks merging | From phase |
|---|---|---|---|
| `lint` | ruff, mypy | Yes | 0 |
| `test` | Unit, property, integration and contract tests, with Postgres and Redis | Yes | 0 |
| `migrations` | Upgrade, downgrade, upgrade, `alembic check` | Yes | 1 |
| `engine` | Tests with real Stockfish in the worker image | Yes | 3 |
| `web` | Lint, unit tests, generated API types up to date | Yes | 4 |
| `e2e` | One browser journey with seeded data | Yes | 4 |
| `ml` | Leakage tests and gates on small samples | Yes | 7, 8, 11, 15 |
| `security` | Dependency scan | Yes, for serious findings | 13 |

**Quality gates**

| Gate | Fails if |
|---|---|
| Coach | Oracle verdicts on 60 labeled claims change, or a new saved run passes the false-claim limit |
| Blunder predictor | Log loss is worse than logistic regression, or calibration error passes its limit |
| Recommender | NDCG@10 falls below the popularity baseline |

Set the limits after the first real measurement. Do not invent them in advance.

There is no fixed coverage target. A high percentage can be reached with tests that check nothing. The rules in [What must never break](#what-must-never-break) matter more.

## Tests by phase

| Phase | Most important check |
|---|---|
| 0 | `/ready` reports a stopped Redis |
| 1 | Every constraint is broken once on purpose |
| 2 | Second import adds zero rows, clocks are right |
| 3 | A killed worker loses nothing |
| 4 | The first blunder can be opened in the browser |
| 5 | Mirror test on 500 random boards |
| 6 | Bad LLM answers end in the fallback |
| 7 | False claims with real citations are caught |
| 8 | Leakage tests on the full data |
| 9 | Training and product features are identical |
| 10 | Similar mistakes never come from another user |
| 11 | Future test and shuffle test |
| 12 | "Most players" appears only above 50% |
| 13 | Authorization test over all routes |
| 14 | A backup is restored, a bad release is rolled back |
| 15 | NDCG matches a hand-computed example |
| 16 | No early reveal in 30 conversations |
| 17 | Tiny-set and restart tests |
| 18 | Every published number can be recomputed |

## Manual review of each phase

Do this before merging.

- [ ] All commands of the phase ran, and I read the output
- [ ] I checked every box under "Definition of Done"
- [ ] I explained each new file in two sentences without looking
- [ ] I solved the phase's problems myself, or can explain the solution I was shown
- [ ] I broke one line on purpose, and the test I expected failed
- [ ] I tried the feature by hand, including one wrong input
- [ ] No secrets, usernames or data files are in the diff
- [ ] `PROGRESS.md` is updated, and new decisions are in [decisions.md](decisions.md)

**When a test fails**

1. Read the first error, not the last.
2. Run only that test.
3. Decide: is the code wrong, or is the expectation wrong?
4. Never delete or loosen a test just to get a green build. If the expectation was wrong, write down why.

**When a test fails only sometimes,** treat it as a bug. Common causes are real time, random values without a seed, and leftovers from other tests.
