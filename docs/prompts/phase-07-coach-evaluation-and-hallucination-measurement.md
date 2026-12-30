# ChessDNA, Phase 7: Coach Evaluation and Hallucination Measurement

## 1. Your role
Senior applied AI engineer specialized in LLM evaluation, with the caution of a researcher.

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
Phases 0 to 6 are complete: the MVP explains mistakes with typed claims, a basic verifier and a fallback. The student writes check_claim and find_uncovered_mentions personally.

## 4. Objective
Measure how often the coach says something false, and compare it fairly with an LLM that gets only a FEN and Stockfish lines. This number is the headline result of the project, so the method must survive a skeptical interviewer.

## 5. Dependencies
- **Previous phases:** 5, 6
- **Existing files:** `coach/service.py`, `coach/verify.py`, `coach/schemas.py`, `facts/`
- **Libraries:** numpy, pandas
- **Datasets:** 120 mistakes from your games, plus games of friends who agree
- **External services:** the same Groq model for both systems
- **Environment variables:** those from Phase 6
- **Tools:** none new

## 6. Implementation requirements
- [ ] **7.1 Freeze the cases** in `evals/coach/cases.py`. Choose 120 mistakes: 40 per severity, spread over game phases and both colors. Store FEN, move, engine result and facts in `evals/coach/cases.jsonl` without usernames. Set aside 20 cases for prompt tuning. Report results only on the other 100.
- [ ] ✍️ **7.2 Write the oracle** in `evals/coach/oracle.py`: `check_claim(claim, board_before, move, engine_result) -> ClaimStatus`. It ignores `fact_refs` and recomputes the truth from the board, using the fact functions. The same oracle judges both systems. Statuses: `supported`, `contradicted`, `unverifiable`.
- [ ] ✍️ **7.3 Find chess statements outside the claims.** In `coach/verify.py`, add `find_uncovered_mentions(message, claims)`. It searches the text for squares, moves, piece-and-square pairs, numbers and motif words that no claim covers. Without it, the model could hide false statements in free text.
- [ ] **7.4 Build the baseline** in `evals/coach/baseline.py`. It gets the FEN, the played move, and the top three engine lines with scores. It uses the same model, temperature, output schema and length limit, and a prompt written with equal care. Only the facts are missing.
- [ ] **7.5 Build the runner** in `evals/coach/run.py`. It saves each answer as soon as it arrives, skips finished cases, and stops cleanly at the daily limit. 100 cases × 2 systems is 200 calls, so expect several days on the free tier.
- [ ] **7.6 Compute the metrics** in `evals/coach/score.py`:

| Metric | Definition | Systems |
|---|---|---|
| False-claim rate | contradicted ÷ (supported + contradicted) | Both |
| Unsupported rate | (contradicted + unverifiable + uncovered mentions) ÷ (all claims + uncovered mentions) | Both |
| Messages with an error | Messages with at least one contradicted claim | Both |
| Claims per message | Average number of claims | Both. Shows whether a system "wins" by saying little |
| Fallback rate | Answers replaced by plain facts | Grounded only |

- [ ] **7.7 Score the coach before and after correction.** Report the raw first answer and the final answer after retry and fallback separately. The final one is filtered by a similar verifier, so its low rate is partly by design. Say this in the report.
- [ ] **7.8 Label by hand** with `evals/coach/label.py`. It shows 50 messages from each system in random order without naming the system. You mark each sentence as true, false or unclear. Ask a stronger player to label 30 of the same messages, and compute kappa.
- [ ] **7.9 Compare the oracle with people.** Report how often it missed an error and how often it flagged a true sentence.
- [ ] **7.10 Write the report** `docs/results/coach-hallucination.md` with bootstrap 95% intervals, ten example errors and a limitations section.
- [ ] **7.11 Add CI gates.** CI cannot call the LLM, so it re-scores saved answers. It fails if the oracle's results on 60 hand-labeled claims change, or if a new saved run has a false-claim rate above the limit you set.

## 7. Files
**New files**

- `evals/coach/cases.py`, `evals/coach/oracle.py`, `evals/coach/baseline.py`, `evals/coach/run.py`, `evals/coach/score.py`, `evals/coach/label.py`, `evals/coach/report.py`
- `evals/coach/cases.jsonl` — frozen cases
- `tests/unit/evals/test_oracle.py`, `tests/unit/evals/test_score.py`
- `tests/fixtures/evals/labeled_claims.jsonl`
- `docs/results/coach-hallucination.md`

**Modified files:** `src/chessdna/coach/verify.py`, `src/chessdna/coach/prompts.py`, `.github/workflows/ci.yml`

**Generated artifacts:** `evals/coach/runs/<date>-<model>-<prompt version>/*.jsonl`

## 8. Constraints
- Both systems use the same model, temperature, schema and length limit.
- Never tune on the 100 test cases.
- Stay below the free-tier limits. The runner must resume after stopping.
- Do not use an LLM as judge. Do not add new product features.
- Never write invented results. Leave placeholders until a run exists.

## 9. Interfaces and data contracts
- EvalCase(case_id, fen, move_uci, severity, phase, side, engine_result, facts, split: "tune" | "test")
- check_claim(claim: Claim, board_before: chess.Board, move: chess.Move, engine_result: EngineResult) -> ClaimStatus
- find_uncovered_mentions(message: str, claims: list[Claim]) -> list[Mention]
- score_run(path: Path) -> CoachMetrics
- Run record: case_id, system, model, prompt_version, raw_response, final_response, tokens, latency_ms

## 10. Error handling
- Daily limit reached: save progress, print how many cases remain, exit with code 0.
- Invalid JSON from a model counts as a failed answer and appears in the report.

## 11. Tests
- **Unit, oracle:** "the knight on f6 is pinned" is `supported` in a pinned position, and `contradicted` after moving the king one square.
- **Unit, mentions:** "Your rook on a1 is trapped" with no matching claim is reported as uncovered.
- **Unit, score:** a tiny hand-computed example with 4 supported and 1 contradicted claims gives 20%.
- **Adversarial test:** a claim that cites a real fact but names another square must be `contradicted`.
- **Edge cases:** a message without claims, two claims about one piece, a line that ends in mate.
- **Manual:** read all contradicted claims of the grounded coach.
- **Commands:** `uv run python -m evals.coach.run --system grounded`, `uv run python -m evals.coach.run --system baseline`, `uv run python -m evals.coach.report`

Avoid these mistakes:

- Writing a weak baseline prompt. Publish it so others can judge.
- Reporting "0% hallucinations". Write "0 of N claims contradicted by our checker", with an interval.
- Treating claims in one message as independent. Resample whole cases.
- Changing prompts after seeing test results. Go back to the tuning cases.
- Ignoring that a coach that says less makes fewer errors. Always report claims per message.

## 12. Expected outputs
Two complete runs, a labeled sample, a report template filled from saved data, and CI gates.

## 13. Acceptance criteria
- [ ] Both systems ran on the same 100 test cases with the same model
- [ ] At least 100 messages were labeled blind, and 30 by a second person
- [ ] The report has intervals, example errors, oracle accuracy and limitations
- [ ] CI fails when you break the oracle on purpose
- [ ] You can explain in one minute why the comparison is fair

## 14. Commands
    uv run pytest tests/unit/evals
    uv run python -m evals.coach.run --system grounded --limit 5
    uv run python -m evals.coach.run --system baseline --limit 5
    uv run python -m evals.coach.report

## 15. Learning plan for this phase
**Understand first:** fair comparison, sample size and intervals, blind labeling.

**Problems I solve before you show me an answer:**

1. The baseline never sees fact IDs. How can the same test judge both systems?
2. How could a system get a low error rate without being good?
3. The checker shares code with the coach. How would you find errors that both have?

**Code I write (✍️):** task 7.2, task 7.3.

**Offer me these too:** the metrics (7.6), the bootstrap interval (7.10).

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
