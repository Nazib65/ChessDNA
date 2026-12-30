# ChessDNA, Phase 5: Deterministic Board-Fact Layer

## 1. Your role
Senior Python engineer who writes precise, well-tested domain logic, and a strong chess player.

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
Phases 0 to 4 are complete: games, evaluations and mistakes in Postgres, and a web viewer. The student writes hanging_pieces, mobility_by_piece_type and outposts personally.

## 4. Objective
Turn a position and a move into a list of true, checkable statements such as "the knight on f6 is attacked twice and defended once". This is the core of ChessDNA. The coach may only say what this layer proves, and the same code later acts as judge when hallucinations are measured.

## 5. Dependencies
- **Previous phases:** 3 (engine lines and scores). Phase 4 helps to inspect results
- **Existing files:** `engine/scoring.py`, `db/models.py`
- **Libraries:** chess. Tests: hypothesis
- **External services, datasets:** none. Fixtures come from your own games
- **Environment variables:** none
- **Tools:** the viewer from Phase 4

## 6. Implementation requirements
- [ ] **5.1 Define the types** in `src/chessdna/facts/types.py`. `FactKind` is an enum, and `Fact` is a frozen Pydantic model with `fact_id`, `kind`, `scope`, `side`, `squares`, `value`, `detail`, `text` and `source`. `fact_id` is the kind plus the first 8 characters of a hash of the content, so the same fact always has the same ID.
- [ ] **5.2 Write the definitions first** in `docs/facts.md`. Each kind gets an exact rule, one example and one non-example. If you cannot write the rule, leave the fact out.

| Kind | Source | Exact meaning |
|---|---|---|
| `hanging_piece` | board | The opponent wins material by capturing on that square, by static exchange evaluation |
| `mobility_delta` | board | Change in the number of pseudo-legal destination squares of a piece type for one side |
| `outpost` | board | Knight or bishop on ranks 4 to 6 (own view), defended by an own pawn, and no enemy pawn can ever attack the square |
| `king_shield_delta` | board | Change in own pawns on the three files around the king, one or two ranks ahead |
| `king_attackers_delta` | board | Change in enemy pieces attacking the squares next to the king |
| `pawn_structure_change` | board | A pawn became isolated, doubled or passed, or stopped being so |
| `pin` | board | A piece is absolutely pinned to its king |
| `fork_threat` | board | One piece attacks two or more enemy pieces that are each worth more, undefended, or a king |
| `material_delta` | board | Change in material, with pawn 1, knight 3, bishop 3, rook 5, queen 9 |
| `best_move` | engine | First move of the first engine line |
| `eval_swing` | engine | The user's win probability before and after |
| `refutation_line` | engine | First 4 to 6 half-moves of the engine line after the played move |
| `clock_state` | game | Time left before the move, in seconds and as a share of the initial time |
| `game_phase` | game | Opening, middlegame or endgame |

- [ ] ✍️ **5.3 Write `hanging_pieces(board) -> list[Fact]`** in `facts/pieces.py`, including a simple static exchange evaluation. Handle attackers lined up behind each other, and pinned defenders.
- [ ] ✍️ **5.4 Write `mobility_by_piece_type(board, side) -> dict[PieceType, int]`** in `facts/pieces.py`. Count destination squares that are not occupied by own pieces, and make it work for the side that is not to move.
- [ ] ✍️ **5.5 Write `outposts(board, side) -> list[Fact]`** in `facts/pieces.py`.
- [ ] **5.6 Write the remaining extractors:** `facts/pawns.py`, `facts/king.py`, pins and forks in `facts/pieces.py`, and engine and clock facts in `facts/line.py`.
- [ ] **5.7 Compare before and after** in `facts/extract.py`: `extract_facts(before: Board, move: Move, context: FactContext) -> list[Fact]`. Report only changes, plus static facts on squares involved in the move or the engine line. `FactContext` carries engine results, clock and phase.
- [ ] **5.8 Build the bundle** in `facts/bundle.py`: `build_bundle(facts, limit=15) -> FactBundle`. Rank by relevance: engine facts, then hanging pieces and material, then king safety, then structure. Assign short names `F1`, `F2`, and so on, which save LLM tokens.
- [ ] **5.9 Write plain sentences.** Every fact's `text` comes from a template and must be readable without an LLM. Phase 6 uses these sentences as its fallback.
- [ ] **5.10 Expose the facts** through `GET /positions/{id}/facts` and a `FactPanel.tsx` that highlights the fact's squares on hover.

## 7. Files
**New files**

- `docs/facts.md` — definitions
- `src/chessdna/facts/types.py`, `src/chessdna/facts/pieces.py`, `src/chessdna/facts/pawns.py`, `src/chessdna/facts/king.py`, `src/chessdna/facts/line.py`, `src/chessdna/facts/extract.py`, `src/chessdna/facts/bundle.py`
- `src/chessdna/api/routers/positions.py`
- `web/src/components/FactPanel.tsx`
- `tests/unit/facts/test_*.py`, `tests/property/test_fact_invariants.py`
- `tests/fixtures/facts/golden.json` — 40 hand-checked positions

**Modified files:** `src/chessdna/api/main.py`, `web/src/app/games/[id]/page.tsx`, `web/src/lib/api-types.ts`

**Generated artifacts:** none

## 8. Constraints
- facts/ contains pure functions only. No database, network, engine process or LLM calls.
- Follow docs/facts.md exactly. If a rule is unclear, ask instead of guessing.
- Mark golden cases as unchecked until the student confirms them.
- Do not build the coach or ML features.

## 9. Interfaces and data contracts
- Fact(fact_id, kind, scope, side, squares, value, detail, text, source)
- FactBundle(position_id, facts: dict[str, Fact], extractor_version: str), keys F1..Fn
- FactContext(eval_before, eval_after, clock_before_ms, initial_ms, phase, side)
- extract_facts(before: chess.Board, move: chess.Move, context: FactContext) -> list[Fact]
- build_bundle(position_id: int, facts: list[Fact], limit: int = 15) -> FactBundle

## 10. Error handling
- An illegal move raises ValueError with FEN and move.
- Missing engine data leaves out engine facts and never invents values.
- GET /positions/{id}/facts returns 409 with code analysis_pending before analysis is done.

## 11. Tests
- **Property tests on random legal positions:**
  - Mirroring the board (swap colors and flip ranks) mirrors every fact.
  - A `material_delta` for a non-capture, non-promotion move is always 0.
  - Every square in a fact exists, and every named piece really stands there.
  - Extraction never changes the input board.
- **Unit example:** White pawns on d4 and f4 with a knight on e5 and no Black d- or f-pawns gives an outpost. Adding a Black pawn on d7 removes it.
- **Golden tests:** 40 positions from your games with the expected facts, checked by hand.
- **Edge cases:** en passant, promotion with check, double check, a king next to the edge.
- **Performance:** measure the 95th percentile over 1,000 positions. Goal: under 20 ms.
- **Commands:** `uv run pytest tests/unit/facts tests/property`

Avoid these mistakes:

- Letting a pinned piece count as a full defender.
- Calling a piece hanging when its capture loses material for the attacker.
- Comparing mobility without fixing the side. After a move, the turn has changed.
- Adding facts like "good position" that nobody can check.
- Having AI write both the extractor and its golden answers. Check the expected facts yourself on a board.

## 12. Expected outputs
Fourteen tested fact kinds, a ranked bundle, an endpoint and a facts panel.

## 13. Acceptance criteria
- [ ] All 14 kinds are defined in `docs/facts.md` with example and non-example
- [ ] Property tests pass on at least 500 random positions per property
- [ ] You checked the 40 golden positions by hand
- [ ] You reviewed the facts for 20 of your own mistakes and found none false
- [ ] The facts panel works in the viewer

## 14. Commands
    uv run pytest tests/unit/facts tests/property
    uv run mypy src
    npm --prefix web run test
    curl http://localhost:8000/api/v1/positions/1/facts

## 15. Learning plan for this phase
**Understand first:** pure functions, attacks and defenders on a board, static exchange evaluation, property-based testing.

**Problems I solve before you show me an answer:**

1. When exactly is a piece hanging? Find two positions where "attacked and undefended" gives the wrong answer.
2. Which rules must hold for every legal position, so that a computer can test them?
3. There are 40 facts but room for 15. Which ones does the coach need?

**Code I write (✍️):** task 5.3, task 5.4, task 5.5.

**Offer me these too:** passed, isolated and doubled pawns (5.6), fact ranking (5.8).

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
