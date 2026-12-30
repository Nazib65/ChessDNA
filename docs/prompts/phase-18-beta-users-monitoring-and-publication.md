# ChessDNA, Phase 18: Beta Users, Monitoring and Publication

## 1. Your role
Senior engineer and technical writer preparing an open-source project for public review.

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
Phases 0 to 17 are complete or deliberately deferred. The app is live, evaluation reports are in docs/results/, and users are being invited.

## 4. Objective
Get at least 10 real players to use ChessDNA, fix what they stumble over, watch the models on current data, and publish the results. An honest report with real users is stronger than another feature.

## 5. Dependencies
- **Previous phases:** 13 and 14 to invite users. All others for the final report. Start inviting right after Phase 14
- **Existing files:** all files in `docs/results/`
- **Libraries:** none new
- **Datasets:** recent Lichess games for the drift check
- **Environment variables:** none
- **Tools:** a screen recorder

## 6. Implementation requirements
- [ ] **18.1 Invite 15 to 20 people** to get 10 active ones: your university's chess club, friends, a Lichess team, and a chess forum if its rules allow it. Tell them what data is stored. Do not post in places that ban self-promotion.
- [ ] **18.2 Watch five first sessions.** Give one task, "find out what you should work on", and stay quiet. Write down where they stop.
- [ ] **18.3 Add feedback buttons.** Under each coach message: "helpful", "not helpful" and "this is wrong". Reports of wrong statements go into a review list, and confirmed ones become evaluation cases.
- [ ] **18.4 Count simple usage** in SQL: active users, analyzed games, coach sessions, solved puzzles, users who return after 7 days. No third-party tracking.
- [ ] **18.5 Build the drift report** in `ml/monitoring/drift.py`. Compare users' games with March 2018: PSI for rating, clock share, phase and motif, plus blunder rate and calibration. Run it monthly by hand. Decide in advance what triggers retraining.
- [ ] **18.6 Fix the top five problems** by number of users affected. Write down what you decided not to do.
- [ ] **18.7 Rerun all evaluations** from a clean checkout with the final versions. Put every number in `docs/results/README.md` with command, commit, data version and date.
- [ ] **18.8 Write the README** using the structure in Part 4, section 6.
- [ ] **18.9 Record the demo** of 2 to 3 minutes, and save a static example that works after the AWS credits end.
- [ ] **18.10 Publish the write-up:** the problem, the fair hallucination comparison, one thing that failed, and the limitations.
- [ ] **18.11 Ask someone to clone the repository** and start it using only the README. Fix each question they ask.

## 7. Files
**New files**

- `ml/monitoring/drift.py`
- `migrations/versions/0009_feedback.py`
- `src/chessdna/api/routers/feedback.py`
- `web/src/components/MessageFeedback.tsx`
- `tests/ml/test_drift.py`, `tests/contract/test_feedback_api.py`
- `docs/results/README.md`, `docs/results/drift.md`, `docs/beta-feedback.md`, `docs/writeup.md`
- `docs/images/` — screenshots and architecture

**Modified files:** `README.md`, `src/chessdna/db/models.py`, `web/src/components/CoachChat.tsx`, `web/src/app/privacy/page.tsx`

**Generated artifacts:** demo video, drift plots

## 8. Constraints
- Never invent users, quotes or numbers. Mark missing results as "not measured".
- No third-party tracking. Feedback is deleted together with the account.
- Add no new product features except feedback buttons.
- The student recruits users, runs sessions and records the video.

## 9. Interfaces and data contracts
- psi(expected: np.ndarray, actual: np.ndarray, bins: int = 10) -> float
- drift_report(reference: Path, month: str) -> DriftReport
- POST /coach/messages/{id}/feedback body: {"rating": "helpful" | "not_helpful" | "wrong", "comment": str | null}
- docs/results/README.md columns: metric, value, interval, command, commit, data version, date

## 10. Error handling
- Too few user games for drift: print the count and stop without a verdict.
- Repeated feedback on a message replaces the old one.

## 11. Tests
- **Unit, drift:** the same data gives a PSI of 0. A clearly shifted rating distribution gives a large value.
- **Unit:** empty groups do not cause a division by zero.
- **Contract:** feedback on another user's message returns 404.
- **Reproducibility:** each number in the README matches the results page and can be recomputed with the listed command.
- **Edge cases:** a user deletes the account after giving feedback. Their text must be gone.
- **Manual:** open the README, site and video on a phone in a private window.
- **Commands:** `uv run --group ml python -m ml.monitoring.drift --month 2027-08`, `uv run pytest`

Avoid these mistakes:

- Inviting users only at the very end, with no time to react.
- Defending the product during a test session.
- Counting registered people as users. Count those who came back.
- Quoting a user without permission.
- Rounding results up. Someone may rerun your code.

## 12. Expected outputs
Feedback feature, drift report, verified results page, final README and write-up draft.

## 13. Acceptance criteria
- [ ] At least 10 people analyzed games and completed a coach session
- [ ] The five most common problems are fixed or answered
- [ ] Every published number has a command, commit and data version
- [ ] A stranger started the project from the README alone
- [ ] Video, write-up and live link are public
- [ ] A plan exists for the day the AWS credits end

## 14. Commands
    uv run alembic upgrade head
    uv run pytest
    uv run --group ml python -m ml.monitoring.drift --month 2027-08
    npm --prefix web run test

## How to work
1. Inspect the repository before changing anything. Read CLAUDE.md, PROGRESS.md, the section for this phase in
   PROJECT_PLAN.md, docs/architecture.md, docs/decisions.md, docs/testing.md, and the code from earlier phases.
2. If the current state differs from the description above, tell me before you continue.
3. Reuse existing components, preserve working behavior, and follow the existing conventions.
4. Implement only this phase. Do not start later phases or add placeholders for them.
5. Tasks marked with ✍️ are mine. Do not implement them. If mine are not finished, create the function signature and
   failing tests, explain what I need to know, and stop there. If I have finished them, review them and suggest
   improvements without rewriting them.
6. Write clean, modular code without unnecessary abstractions. Add meaningful tests.
7. Never invent results, datasets, APIs or numbers. Look up current documentation when you are unsure.
8. If you have repository access, make the changes directly on a new branch. If you only have chat access, return
   complete file contents with exact paths and the commands to run.
9. Run all available tests. Report any test you could not run, and why.
10. Update PROGRESS.md. Update docs/architecture.md, docs/decisions.md, docs/testing.md and README.md if this phase
    changed what they describe. Put only measured results in them.
11. Finish with: files created and changed, important decisions with reasons, how I can verify the work locally,
    remaining limitations, and three questions that test whether I understood the code.
