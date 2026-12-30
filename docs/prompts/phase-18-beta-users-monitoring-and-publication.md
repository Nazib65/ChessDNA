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

## 15. Learning plan for this phase
**Understand first:** drift, watching users without leading them, honest reporting.

**Problems I solve before you show me an answer:**

1. Users' games differ from your training data. Is the model now wrong? How would you know?
2. Ten people use the app. Which claims can you make, and which not?
3. Five users want five different things. What do you build?

**Code I write (✍️):** none fixed in this phase.

**Offer me these too:** `psi` (18.5), the write-up, in your own words (18.10).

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
