# ChessDNA, Phase 6: Grounded Coach and What-If Boards (MVP)

## 1. Your role
Senior AI engineer who treats LLM output as untrusted input and designs for failure.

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
Phases 0 to 5 are complete: import, analysis, viewer, and a tested fact engine with FactBundle aliases F1..Fn. No LLM code exists.

## 4. Objective
Explain a mistake in plain language using only facts from Phase 5, and answer "why not X?" with a line that plays on a side board. After this phase the **MVP** works from import to explanation.

## 5. Dependencies
- **Previous phases:** 3, 4, 5
- **Existing components:** `StockfishEngine`, `extract_facts`, `build_bundle`, `Board.tsx`, the `interactive` queue
- **Libraries:** openai (used only as a client for compatible APIs)
- **External services:** a free Groq account. Ollama on your laptop as a second provider
- **Environment variables:** `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL`, `LLM_TIMEOUT_S` (default 20), `LLM_DAILY_REQUEST_LIMIT` (default 90)
- **Tools:** Ollama

## 6. Implementation requirements
- [ ] **6.1 Choose the model.** Test the models on Groq's free tier with 20 of your mistakes. Record valid JSON rate, tokens and latency in `docs/adr/0003-llm-choice.md`. Read Groq's data policy and write down what it says about stored prompts.
- [ ] **6.2 Write the schemas** in `src/chessdna/coach/schemas.py`: `Claim` and `CoachResponse` from the shared contracts. Strict mode needs every field to be required, so optional fields are nullable, and extra fields are forbidden.
- [ ] **6.3 Write the client** in `coach/llm.py`: `class LLMClient` with `complete_structured(messages, schema) -> LLMResult[T]`. It returns the parsed object, tokens and latency. A Redis counter stops calls at `LLM_DAILY_REQUEST_LIMIT`, before Groq does.
- [ ] **6.4 Write the prompt** in `coach/prompts.py` with a `PROMPT_VERSION`. The rules:
  - Use only the listed facts, and cite them by alias.
  - Put every chess statement into `claims`.
  - Do not calculate or suggest moves that are not in the facts.
  - Adjust the wording to the player's rating.
  - Keep the whole request under about 1,500 tokens. Groq's free tier allows 8,000 tokens a minute and 200,000 a day.
- [ ] **6.5 Write the basic check** in `coach/verify.py`: `verify_response(response, bundle) -> VerificationResult`. In this phase it checks that each `fact_ref` exists and that the claim's kind, side, squares and value match the fact. Phase 7 makes it stricter.
- [ ] **6.6 Write the fallback** in `coach/fallback.py`: `render_facts(bundle) -> CoachResponse`. It joins the fact sentences without an LLM and marks the message as `fallback`.
- [ ] **6.7 Write the service** in `coach/service.py`: `explain_mistake(mistake_id, user) -> CoachMessage`. Steps: build the bundle, call the LLM, verify, retry once with the listed errors, then fall back. Reuse a saved answer if mistake, prompt version and model are unchanged.
- [ ] **6.8 Add tables** with migration `0002_coach.py`: `coach_sessions` and `coach_messages`.
- [ ] **6.9 Build what-if** in `engine/whatif.py`: `refute(position_id, move_uci) -> WhatIfResult`.
  - Check that the move is legal, then search with `interactive-v1`.
  - Return the line in UCI and SAN, the win-probability change, facts for the move, and arrows.
  - If the move is fine, say so. Not every question has a refutation.
  - `POST /positions/{id}/what-if` returns 202 and a job ID. `GET /what-if/{job_id}` returns the result.
  - Save the user ID with the job. Anyone else who asks for it gets 404.
- [ ] **6.10 Build the UI:** `CoachPanel.tsx` shows the message, and each claim links to its fact and squares. `WhatIfBoard.tsx` opens when the user tries a move and plays the line step by step.
- [ ] **6.11 Add a separate `worker-interactive` container,** so what-if requests never wait behind long imports.

## 7. Files
**New files**

- `src/chessdna/coach/schemas.py`, `src/chessdna/coach/prompts.py`, `src/chessdna/coach/llm.py`, `src/chessdna/coach/service.py`, `src/chessdna/coach/verify.py`, `src/chessdna/coach/fallback.py`
- `src/chessdna/engine/whatif.py`
- `src/chessdna/api/routers/coach.py`, `src/chessdna/api/routers/whatif.py`
- `migrations/versions/0002_coach.py`
- `web/src/components/CoachPanel.tsx`, `web/src/components/WhatIfBoard.tsx`
- `tests/unit/coach/test_verify.py`, `tests/unit/coach/test_service.py`, `tests/integration/test_whatif.py`, `tests/contract/test_coach_api.py`
- `docs/adr/0003-llm-choice.md`

**Modified files:** `src/chessdna/db/models.py`, `src/chessdna/config.py`, `src/chessdna/jobs/tasks.py`, `compose.yaml`, `web/src/app/games/[id]/page.tsx`

**Generated artifacts:** none

## 8. Constraints
- Free tier limits: 10 requests a minute, 100 a day, 8,000 tokens a minute, 200,000 tokens a day per model. Re-check them at console.groq.com/docs/rate-limits.
- Never send a FEN, a username or a game link to the LLM in the grounded coach.
- No agent framework. No tool calling yet. No multi-turn Socratic flow yet.
- Tests and CI must not call a real LLM.

## 9. Interfaces and data contracts
- Claim(claim_id, kind: FactKind, fact_refs: list[str], side: str | None, squares: list[str], value: str | None, text: str)
- CoachResponse(stage: "answer", message: str, claims: list[Claim])
- LLMClient.complete_structured(messages: list[dict], schema: type[T]) -> LLMResult[T]
- verify_response(response: CoachResponse, bundle: FactBundle) -> VerificationResult
- render_facts(bundle: FactBundle) -> CoachResponse
- explain_mistake(mistake_id: int, user: User) -> CoachMessage
- refute(position_id: int, move_uci: str) -> WhatIfResult(line_uci, line_san, win_prob_before, win_prob_after, facts, arrows)

## 10. Error handling
- Any LLM problem leads to the fallback, with the reason stored in the message row.
- An illegal what-if move returns 422 with code illegal_move.
- An unknown, expired or foreign what-if job returns 404 with code job_not_found.
- Never log prompts together with API keys.

## 11. Tests
- **Unit, verifier:** a claim citing `F9` in a bundle of eight facts is `unverifiable`. A claim with the wrong square is `contradicted`.
- **Unit, service with a fake LLM:** first answer bad and second good gives two calls and a verified message. Two bad answers give the fallback.
- **Failure scenarios:** timeout, 429, invalid JSON and used-up daily limit all end in a fallback, never in a 500.
- **Integration:** a what-if move that hangs the queen returns a line that captures it.
- **Security:** user B requests user A's what-if job and gets 404.
- **Edge cases:** the played move was mate, the what-if move is illegal (422), the what-if move is the best move.
- **CI:** always uses the fake LLM. Real calls run only by hand.
- **Manual:** read 20 explanations next to the board and note every wrong sentence. These notes become your first eval cases.
- **Commands:** `uv run pytest tests/unit/coach tests/integration/test_whatif.py`

Avoid these mistakes:

- Sending a FEN to the grounded coach. The model will try to read the board and invent things. Send facts only.
- Believing that a cited fact makes a sentence true. This is why Phase 7 exists.
- Editing prompts without raising `PROMPT_VERSION`. Results then cannot be compared.
- Letting user text change the rules. Treat it as data, and keep instructions in the system message.
- Spending the daily quota on development. Use Ollama or the fake client.

## 12. Expected outputs
A working MVP: verified explanations, a fallback, what-if lines on a side board, and full records of each answer.

## 13. Acceptance criteria
- [ ] **MVP demo:** import, open a blunder, read a checked explanation, ask "why not X?", watch the refutation
- [ ] With the LLM key removed, the coach still answers using facts
- [ ] Every coach message is stored with facts, model, prompt version and check result
- [ ] What-if takes under 5 seconds for 95% of 50 requests on your laptop
- [ ] You wrote notes on 20 explanations

## 14. Commands
    uv run alembic upgrade head
    uv run pytest
    docker compose up -d --build --wait
    npm --prefix web run test ; npm --prefix web run e2e

## 15. Learning plan for this phase
**Understand first:** why language models invent reasons, structured output, grounding, fallbacks.

**Problems I solve before you show me an answer:**

1. What should the model receive, and what should you deliberately hide from it?
2. The model cites a real fact but names the wrong square. How does your code notice?
3. The free quota is used up at noon. What does the user see?

**Code I write (✍️):** none fixed in this phase.

**Offer me these too:** `verify_response` (6.5), the retry and fallback flow in `explain_mistake` (6.7), the first version of the prompt (6.4).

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
