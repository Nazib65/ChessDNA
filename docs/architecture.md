# Architecture

**Status: planned.** Nothing here is built yet. When a phase changes a component or a data flow, update this file in the same pull request. Reasons behind the design are in [decisions.md](decisions.md).

**Contents:** [Main idea](#main-idea) · [System overview](#system-overview) · [Components](#components) · [Code boundaries](#code-boundaries) · [Data model](#data-model) · [Data flows](#data-flows) · [Grounding](#grounding-how-a-claim-is-checked) · [Machine learning](#machine-learning) · [Failures](#failures-and-recovery) · [Security](#security-and-privacy) · [Deployment](#deployment) · [Limits](#known-limits)

## Main idea

> The LLM writes the sentences. Code decides what is true.

Three rules follow from this:

1. **Facts come from code.** Python and Stockfish compute every fact before the LLM is called.
2. **The LLM's answer is checked.** Each chess statement must be a typed claim that code can test.
3. **There is always a fallback.** If the LLM fails, the user sees the verified facts as plain sentences.

## System overview

```mermaid
flowchart LR
    WEB[Web app<br/>Next.js + chessground] -->|HTTPS, JSON| API[FastAPI]
    API --> PG[(PostgreSQL<br/>+ pgvector)]
    API -->|job IDs| RD[(Redis)]
    RD --> WM[Import worker]
    RD --> WA[Analysis worker]
    RD --> WI[Interactive worker]
    WM --> LI[Lichess API]
    WM --> PG
    WA --> SF1[Stockfish]
    WA --> ML[Motif and blunder models<br/>Maia-2]
    WA --> PG
    WI --> SF2[Stockfish]
    WI --> PG
    API --> CO[Coach service]
    CO --> FA[Fact engine]
    CO --> LLM[Groq or Ollama]
    CO --> VE[Claim verifier]
    TR[Offline training<br/>on the laptop] -.model files.-> WA
```

## Components

| Component | Does | Never does | Phase |
|---|---|---|---|
| Web app | Shows boards, profile, chat and puzzles | Decides chess truth or flips evaluation signs | 4 |
| API | Checks input and ownership, reads data, creates jobs | Runs Stockfish in a request | 0, 2 |
| Import worker | Downloads games, one Lichess request at a time | Runs Stockfish | 2 |
| Analysis worker | Evaluates positions, finds mistakes, runs models | Calls Lichess | 3, 9, 11, 12 |
| Interactive worker | Short what-if searches | Long jobs | 6 |
| Fact engine | Turns boards and engine lines into facts | Uses network, database or LLM | 5 |
| Coach service | Builds facts, calls the LLM, applies checks | Returns unchecked claims | 6, 16 |
| Claim verifier | Compares claims with facts | Uses an LLM | 6, 7 |
| PostgreSQL | Holds all permanent data, including job state | | 0, 1 |
| Redis | Carries job IDs, counts rate limits, caches profiles | Holds the only copy of anything | 0, 2 |

**Why three workers?** Each queue has a different speed. A what-if question should take seconds, while analyzing 100 games takes minutes. With one shared queue, the question would wait behind the games.

## Code boundaries

```mermaid
flowchart TD
    api --> coach & jobs & habits & recommend & auth & db
    jobs --> ingest & engine
    ingest --> lichess & db
    engine --> facts & habits & blunder & human & db
    coach --> facts & habits & db
    recommend --> habits & db
    habits --> facts & db
    ml[ml/ and evals/] --> facts & habits & blunder & coach
```

- `facts/`, `engine/scoring.py` and `lichess/parser.py` are pure code. They take values and return values, so they are easy to test.
- `facts/` may use `engine/scoring.py`, but never the parts of `engine/` that start Stockfish.
- `chessdna` never imports `ml/` or `evals/`.
- **Feature code exists once.** Training imports the same feature functions as the running product. Two copies would slowly drift apart and make the model wrong without any error message.

## Data model

```mermaid
erDiagram
    users ||--o{ import_jobs : requests
    users ||--o{ games : owns
    games ||--|{ positions : contains
    games ||--o{ analysis_jobs : has
    positions }o--o{ engine_evals : "matched by epd"
    positions ||--o| mistakes : "may be"
    positions ||--o{ position_risks : has
    mistakes ||--o{ mistake_motifs : tagged
    mistakes ||--o| mistake_contexts : has
    mistakes ||--o{ mistake_embeddings : has
    mistakes ||--o{ coach_sessions : discussed
    coach_sessions ||--|{ coach_messages : contains
    users ||--o{ puzzle_attempts : makes
    puzzles ||--o{ puzzle_attempts : receives
```

The full column list is in [PROJECT_PLAN.md](../PROJECT_PLAN.md#4-system-architecture). These rules matter most:

| Rule | Enforced by |
|---|---|
| A user cannot have the same game twice | Unique (`user_id`, `lichess_game_id`) |
| A position is evaluated once per engine setting | Unique (`epd`, `engine_version`, `nodes`, `multipv`) |
| A game is analyzed once per profile | Unique (`game_id`, `profile`) |
| Only one active import per user | Partial unique index |
| Deleting a user deletes all their data | `ON DELETE CASCADE` |
| Scores are stored from White's point of view | Converted only in `win_prob_for()` |

`engine_evals` and `human_predictions` belong to no user. They describe positions, so they stay when an account is deleted.

**Positions and plies.** `ply` is the number of half-moves already played. The row for ply 10 holds the board *before* the 11th half-move, together with that move. The final position has no move.

## Data flows

### 1. Import and analysis

```mermaid
sequenceDiagram
    actor U as User
    participant A as API
    participant P as PostgreSQL
    participant R as Redis
    participant I as Import worker
    participant L as Lichess
    participant W as Analysis worker
    U->>A: POST /imports
    A->>P: create import_job
    A->>R: enqueue job ID
    A-->>U: 202 + job ID
    R->>I: job ID
    I->>L: stream finished games
    loop each game
        L-->>I: one game
        I->>P: save game, positions and analysis_job (one transaction)
        I->>R: enqueue analysis job ID
    end
    R->>W: job ID
    W->>P: claim job
    W->>P: look up existing evaluations
    W->>W: Stockfish on missing positions
    W->>P: save evaluations
    W->>P: replace mistakes, mark job done
    loop every 2 seconds
        U->>A: GET /imports/{id}
        A-->>U: status and counts
    end
```

### 2. Life of an analysis job

```mermaid
stateDiagram-v2
    [*] --> queued
    queued --> running: worker claims it
    running --> done: all results saved
    running --> queued: error, fewer than 3 attempts
    running --> running: lock older than 15 minutes, another worker takes over
    running --> failed: third error
    failed --> queued: restarted by hand
    done --> [*]
```

A queue may deliver the same job twice, and a worker can die at any moment. The job is therefore **idempotent**: running it again gives the same result. Existing evaluations are skipped, and mistakes are replaced in one transaction.

### 3. Coach answer

```mermaid
sequenceDiagram
    actor U as User
    participant C as Coach service
    participant F as Fact engine
    participant M as LLM
    participant V as Verifier
    U->>C: explain this mistake
    C->>F: board, move, engine lines
    F-->>C: FactBundle F1 to F15
    C->>M: facts and rules, no FEN
    M-->>C: message + typed claims
    C->>V: claims + facts
    alt all claims supported
        V-->>C: passed
        C-->>U: explanation
    else problems found
        V-->>C: list of problems
        C->>M: one retry with the problems
        M-->>C: new answer
        C->>V: check again
        V-->>C: passed or failed
        C-->>U: explanation, or plain facts if it failed
    end
```

### 4. What-if question

1. The user moves a piece. The API checks ownership and that the move is legal.
2. The interactive worker searches the new position with 1,000,000 nodes.
3. The result has the refutation line, the change in win probability, facts and arrows.
4. The browser plays the line on a side board. Only the user who asked can read the result.

If the move is good, the answer says so. Not every question has a refutation.

### 5. Socratic session

```mermaid
stateDiagram-v2
    [*] --> observe
    observe --> focus: good answer
    observe --> hint: wrong or unsure
    focus --> reveal: move found
    focus --> hint: wrong or unsure
    hint --> focus: hint given
    hint --> reveal: two hints used
    observe --> reveal: "Just tell me"
    focus --> reveal: "Just tell me"
    hint --> reveal: "Just tell me"
    reveal --> reflect
    reflect --> [*]
```

Code chooses the stage. Before `reveal`, the best move is not in the prompt, so the LLM cannot give it away from there.

## Grounding: how a claim is checked

Example data for illustration:

| Step | Example |
|---|---|
| Fact | `F3`: kind `hanging_piece`, side `white`, squares `["e4"]`, text "White's knight on e4 can be captured for free." |
| LLM claim | kind `hanging_piece`, `fact_refs: ["F3"]`, side `white`, squares `["e4"]` |
| Verdict | `supported` |
| Bad claim | Same, but squares `["d4"]` → `contradicted` |
| Hidden claim | The text says "your rook on a1 is trapped", but no claim covers it → *uncovered mention* |

There are two checkers, and the difference matters:

| | Verifier | Oracle |
|---|---|---|
| Location | `src/chessdna/coach/verify.py` | `evals/coach/oracle.py` |
| Runs | On every live answer | Only in evaluations |
| Compares claims with | The facts given to the LLM | The board and the engine result |
| Works for the plain LLM baseline | No, it received no facts | Yes |

## Machine learning

| Model | Input | Output | Trained on | Phase |
|---|---|---|---|---|
| Motif classifier | Position and engine line | Probability for 12 motifs | Lichess puzzles | 9 |
| Blunder predictor | Player, clock and position *before* the move | Calibrated blunder probability | March 2018 games | 11 |
| Maia-2 (not trained here) | Position and ratings | Probability of each human move | Its authors' data | 12 |
| Puzzle ranker | Weakness profile and puzzle | Order of puzzles | Later mistakes of March 2018 players | 15 |
| Own move model | Position, ratings, clock | Probability of each move | March 2018 games | 17, offline only |

```mermaid
flowchart LR
    A[Lichess month<br/>6.57 GB] -->|stream and filter| B[games.parquet]
    B --> C[positions.parquet]
    C --> D{Split by date}
    D -->|1 to 20| E[Train]
    D -->|21 to 24| F[Calibrate]
    D -->|25 to 31| G[Test]
    E --> H[MLflow run]
    F --> H
    H --> I[artifacts/ model + metadata.json]
    I --> J[Analysis worker]
```

`metadata.json` lists the features, data version and commit. If its feature list differs from the code, the model does not load.

## Failures and recovery

| Failure | What happens | What the user sees |
|---|---|---|
| Lichess returns 429 | Wait 60 seconds, up to 3 times | Import takes longer |
| Import stops halfway | Saved games stay. A new import adds the rest | "Import failed, try again" |
| Worker dies | Another worker takes the job after 15 minutes | Analysis takes longer |
| Redis loses its data | `requeue-analysis` rebuilds the queue from Postgres | A delay |
| Stockfish crashes | Restart and retry, up to 3 attempts | A delay, or "analysis failed" |
| LLM is slow, down or out of quota | Plain verified facts | A simpler but correct answer |
| LLM makes a false claim | One retry, then plain facts | A correct answer |
| A model file is missing | That feature is skipped and logged | The label or number is absent |
| PostgreSQL is down | `/ready` returns 503 | An error page |

## Security and privacy

- **Login:** Lichess OAuth with PKCE. No passwords. The Lichess token is revoked right after login.
- **Sessions:** a signed JWT in an `HttpOnly` cookie. Raising `session_version` ends all sessions.
- **Ownership:** each query filters by user. Someone else's data returns 404, so its existence stays hidden.
- **LLM provider:** receives facts and the user's messages. It never gets usernames, game links or, in the grounded coach, FENs.
- **Untrusted input:** user messages, LLM output and Lichess data are all checked.
- **Opponents:** only the rating is stored, not the name.
- **Fair play:** only finished games are imported, and no endpoint accepts a free position.
- **Deletion:** removes all user rows at once. Backups expire after 14 days.

## Deployment

| | Development | Production (Phase 14) |
|---|---|---|
| Where | Docker Compose on the laptop | The same Compose stack on one EC2 instance |
| HTTPS | None, only `127.0.0.1` | Caddy |
| Public ports | None | 80 and 443 |
| User | `DEV_LICHESS_USERNAME` | Lichess login |
| Training | Laptop or Kaggle | Never on the server |

## Known limits

- `epd` ignores repetitions and the fifty-move rule. A few drawn endgames may be judged slightly wrong.
- 200,000 nodes per position is a compromise. Phase 3 measures how often a deeper search changes the verdict.
- The oracle uses the same fact code as the coach. A bug there affects both, which is why people label a sample too.
- The coach can only discuss ideas that have a fact kind. Long-term plans are mostly out of reach.
- One server means short outages during updates.
