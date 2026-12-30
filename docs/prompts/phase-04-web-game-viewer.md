# ChessDNA, Phase 4: Web Game Viewer

## 1. Your role
Senior full-stack engineer who builds small, clear and accessible React interfaces.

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
Phases 0 to 3 are complete: import and analysis work through FastAPI endpoints, evaluations and mistakes are in Postgres. No frontend exists.

## 4. Objective
Give the project a face: a web page where you import games, follow progress, step through a game and jump to your mistakes. From here on, you can see problems in the data instead of guessing.

## 5. Dependencies
- **Previous phases:** 2, 3
- **Existing components:** endpoints for imports, games and analysis
- **Libraries:** next, react, typescript, `@lichess-org/chessground`, chessops, `@tanstack/react-query`, openapi-typescript. Tests: vitest, playwright
- **External services:** none
- **Environment variables:** `API_INTERNAL_URL`
- **Tools:** Node 24 (installed)

## 6. Implementation requirements
- [ ] **4.1 Create the app** in `web/` with the App Router and TypeScript strict mode. Send `/api/*` to FastAPI through a Next.js rewrite. The browser then sees one origin, so no CORS setup is needed, and cookies stay simple in Phase 13.
- [ ] **4.2 Generate types.** `npm run gen:api` creates `web/src/lib/api-types.ts` from `/openapi.json`. CI fails if the file is out of date.
- [ ] **4.3 Write the API client** in `web/src/lib/api.ts`. One function per endpoint. It turns the shared error shape into a typed `ApiError`.
- [ ] **4.4 Build `Board.tsx`.** Props: `fen`, `orientation`, `lastMove`, `shapes`, `movable`, `onMove`. Create chessground once in an effect, update it with `set()`, and destroy it on unmount. Legal moves come from chessops.
- [ ] **4.5 Build the import page** `/`. A form with the number of games, then progress from polling every 2 seconds until the job ends.
- [ ] **4.6 Build the game list** `/games`. Show date, color, result, ratings, opening, analysis state and mistake counts, with a "load more" button.
- [ ] **4.7 Build the viewer** `/games/[id]`.
  - `MoveList.tsx`: moves with severity marks.
  - `EvalChart.tsx`: win probability by ply. Clicking a point jumps to it.
  - `MistakePanel.tsx`: the played move, the best move, and the drop in percentage points. Arrows: played move in red, best move in green.
  - Keyboard: left and right arrows change the move.
- [ ] **4.8 Handle every state.** Each page has loading, empty, error and "analysis running" views. Show the `request_id` in error messages.
- [ ] **4.9 Extend `GET /games`** with `analysis_status` and `mistake_counts`. Compute them in one query, not one query per game.
- [ ] **4.10 Add the web container** `docker/web.Dockerfile` and a `web` service.

## 7. Files
**New files**

- `web/package.json`, `web/next.config.ts`, `web/tsconfig.json`
- `web/src/lib/api.ts`, `web/src/lib/api-types.ts`
- `web/src/components/Board.tsx`, `web/src/components/MoveList.tsx`, `web/src/components/EvalChart.tsx`, `web/src/components/MistakePanel.tsx`
- `web/src/app/page.tsx`, `web/src/app/games/page.tsx`, `web/src/app/games/[id]/page.tsx`
- `web/tests/unit/board.test.tsx`, `web/tests/e2e/viewer.spec.ts`
- `docker/web.Dockerfile`

**Modified files:** `compose.yaml`, `.github/workflows/ci.yml`, `src/chessdna/api/routers/games.py`, `src/chessdna/api/schemas.py`

**Generated artifacts:** `web/src/lib/api-types.ts`

## 8. Constraints
- Next.js App Router, TypeScript strict. No component library unless you justify it in one sentence.
- Chessground is GPL-3.0, which fits this project's license.
- Do not add chat, what-if, profile or login.

## 9. Interfaces and data contracts
- Board props: fen: string; orientation: "white" | "black"; lastMove?: [Key, Key]; shapes?: DrawShape[]; movable?: boolean; onMove?: (uci: string) => void
- GET /api/v1/games item adds analysis_status and mistake_counts: {inaccuracy, mistake, blunder}
- Win probabilities from the API are for the user. The UI never flips signs itself.

## 10. Error handling
- ApiError(code, message, requestId). Network failures become code network_error.
- Polling stops on failed or done, and after 10 minutes without change.

## 11. Tests
- **Unit:** `Board` updates when `fen` changes without creating a second board.
- **Unit:** a Black game shows the board from Black's side, and the chart shows the *user's* win probability.
- **End-to-end (Playwright, seeded database):** open the list, open a game, click the first blunder, and see both arrows.
- **Edge cases:** a game without mistakes, a failed analysis, a game that ended in checkmate.
- **Failure scenario:** stop the API. The page shows an error and a retry button, not a blank screen.
- **Manual:** use the viewer at a width of 375 pixels and with the keyboard only.
- **Commands:** `npm --prefix web run lint`, `npm --prefix web run test`, `npm --prefix web run e2e`

Avoid these mistakes:

- Re-creating chessground on every render. It flickers and leaks memory.
- Showing White's evaluation to a Black player. Convert before drawing.
- Using color alone for mistakes. Add symbols such as `??` and `?`.
- Counting mistakes with one query per game. Check the SQL log.
- Copying Lichess artwork with unclear licenses. Record the license of every piece set in the README.

## 12. Expected outputs
Three working pages, a tested Board component, generated API types and one browser test in CI.

## 13. Acceptance criteria
- [ ] You can import, wait, and open your worst blunder without using a terminal
- [ ] Each page handles loading, empty and error states
- [ ] The end-to-end test passes in CI
- [ ] `GET /games` runs a fixed number of SQL queries for any page size
- [ ] A friend can use the viewer without instructions

## 14. Commands
    docker compose up -d --build --wait
    npm --prefix web ci
    npm --prefix web run gen:api
    npm --prefix web run lint ; npm --prefix web run test ; npm --prefix web run e2e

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
