# ChessDNA, Phase 13: Accounts, Privacy and Abuse Limits

## 1. Your role
Senior security-minded backend engineer who explains threats in plain words.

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
Phases 0 to 12 are complete for one development user. get_current_user() in api/deps.py returns the user from DEV_LICHESS_USERNAME. users.session_version exists.

## 4. Objective
Make the app safe for people other than you. Users log in with Lichess, see only their own data, can export or delete it, and cannot use up your free quotas. This must be finished before the app goes online.

## 5. Dependencies
- **Previous phases:** 2, 4, 6, 10
- **Existing files:** `api/deps.py` with `get_current_user()`, `db/models.py`
- **Libraries:** pyjwt, httpx
- **External services:** Lichess OAuth. Lichess accepts public clients without registration, and requires PKCE with S256
- **Environment variables:** `SESSION_SECRET`, `PUBLIC_BASE_URL`, `LICHESS_CLIENT_ID`
- **Tools:** a second Lichess account for testing

## 6. Implementation requirements
- [ ] **13.1 Write the login** in `src/chessdna/auth/lichess_oauth.py`.
  1. `GET /auth/lichess/login` creates `state` and a PKCE verifier, stores them in Redis for 10 minutes, ties them to the browser with a short-lived cookie, and redirects to Lichess.
  2. `GET /auth/lichess/callback` checks and deletes the `state`, exchanges the code, and calls `GET /api/account` for ID and username.
  3. Create or update the user. Then revoke the Lichess token, because public games need no token. Request no scopes.
- [ ] **13.2 Write sessions** in `auth/sessions.py`: a signed JWT with `sub`, `session_version`, `iat` and `exp` (7 days), in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie. Raising `users.session_version` logs out all devices.
- [ ] **13.3 Replace `get_current_user()`** in `api/deps.py`. The development user stays available only outside production.
- [ ] **13.4 Protect changing requests** by checking the `Origin` header on `POST` and `DELETE`, in addition to `SameSite`.
- [ ] **13.5 Import only your own games.** `POST /imports` always uses the logged-in username.
- [ ] **13.6 Test authorization automatically.** `tests/contract/test_authorization.py` goes through all routes in the OpenAPI schema. Without login each returns 401, except a short public list. With another user's ID, including what-if job IDs, each returns 404. New routes are covered automatically.
- [ ] **13.7 Add limits** in `api/ratelimit.py` with Redis counters:

| Action | Limit per user | Reason |
|---|---|---|
| Imports | 3 a day, 200 games each | Engine time |
| What-if | 60 an hour | Engine time |
| Coach messages with LLM | 10 a day | 100 shared requests a day. Afterwards, plain facts |
| All requests | 120 a minute | General protection |

- [ ] **13.8 Add export and deletion.** `GET /me/export` returns JSON. `DELETE /me` needs the username typed as confirmation, cancels running jobs, and deletes the user row, so the database removes the rest. Also clear Redis keys.
- [ ] **13.9 Write the privacy page** `/privacy`: what is stored, what is sent to the LLM provider (facts and the user's messages, no username), how long it is kept, how to delete it, and that no live games are supported.
- [ ] **13.10 Run a security review.** Use Claude Code's `/security-review`, add dependency scanning to CI, and set security headers.

## 7. Files
**New files**

- `src/chessdna/auth/lichess_oauth.py`, `src/chessdna/auth/sessions.py`
- `src/chessdna/api/routers/auth.py`, `src/chessdna/api/routers/me.py`, `src/chessdna/api/ratelimit.py`
- `web/src/app/login/page.tsx`, `web/src/app/settings/page.tsx`, `web/src/app/privacy/page.tsx`
- `tests/unit/auth/test_sessions.py`, `tests/integration/test_oauth.py`, `tests/integration/test_delete_user.py`
- `tests/contract/test_authorization.py`, `tests/integration/test_ratelimit.py`
- `docs/adr/0004-auth.md`

**Modified files:** `src/chessdna/api/deps.py`, `src/chessdna/api/main.py`, `src/chessdna/api/routers/imports.py`, `src/chessdna/config.py`, `web/src/lib/api.ts`, `.github/workflows/ci.yml`

**Generated artifacts:** none

## 8. Constraints
- Lichess OAuth: PKCE S256, unregistered public client, no refresh tokens, no scopes. Check https://lichess.org/api before coding.
- Do not store Lichess tokens. Never log tokens, codes or cookies.
- No password login. No admin panel.
- Every new endpoint must be covered by the automatic authorization test.

## 9. Interfaces and data contracts
- create_session_token(user: User) -> str; read_session_token(token: str) -> SessionClaims
- get_current_user() -> User keeps its signature
- rate_limit(action: str, limit: int, window_s: int) as a FastAPI dependency
- DELETE /me body: {"confirm_username": str}

## 10. Error handling
- 401 not_authenticated, 404 for data of others, 403 bad_origin, 429 rate_limited with Retry-After.
- OAuth errors return to the login page with a short code, never raw provider text.
- If Redis is down, expensive actions are refused, and reading continues.

## 11. Tests
- **OAuth with a fake Lichess server:** success, wrong `state`, reused `state`, denied access, failed token exchange.
- **Sessions:** expired, changed, wrongly signed and `alg: none` tokens are all rejected.
- **Deletion:** afterwards, no table with a `user_id` contains the user, and shared `engine_evals` remain.
- **Rate limit:** request 121 in a minute returns 429 with `Retry-After`.
- **Edge cases:** a Lichess username change (same ID), deletion during a running import.
- **Manual:** log in with two accounts in two browsers and try to open each other's URLs.
- **Commands:** `uv run pytest tests/contract/test_authorization.py tests/unit/auth tests/integration`

Avoid these mistakes:

- Skipping the `state` check. An attacker could log a victim into the wrong account.
- Accepting any algorithm when decoding a JWT. Fix it to `HS256`.
- Checking ownership only in the UI.
- Sending users to a `next` URL without checking it.
- Forgetting data outside main tables: Redis, queued jobs and logs.

## 12. Expected outputs
Working Lichess login, isolated users, export, deletion, limits and a privacy page.

## 13. Acceptance criteria
- [ ] Two real accounts can use the app without seeing each other's data
- [ ] The authorization test covers every route automatically
- [ ] Deletion leaves no user rows behind, proven by a test
- [ ] One user cannot use up the shared LLM quota
- [ ] The app refuses to start in production with a development user or a weak secret

## 14. Commands
    uv run pytest
    npm --prefix web run test ; npm --prefix web run e2e
    docker compose up -d --build --wait

## 15. Learning plan for this phase
**Understand first:** authentication versus authorization, OAuth2 with PKCE, JWT and cookies, CSRF.

**Problems I solve before you show me an answer:**

1. What could an attacker do if you did not check `state`?
2. A JWT is valid for 7 days. How can a user log out everywhere right now?
3. You add a new endpoint next month and forget the ownership check. What would catch it?

**Code I write (✍️):** none fixed in this phase.

**Offer me these too:** the automatic authorization test (13.6), session tokens (13.2).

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
