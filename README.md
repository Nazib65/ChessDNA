# ChessDNA

**An AI chess coach that learns how you play, and only tells you what it can prove.**

> 🚧 **Status: planning.** The design is finished and development is about to start. There is nothing to run yet. Features below are planned unless marked as done. See [PROGRESS.md](PROGRESS.md).

## The problem

Chess engines tell you *which* move is best, but not *why*. AI chatbots explain moves fluently, but they do not calculate chess, so they can invent reasons that are not true on the board. As a learner, you cannot tell the difference.

## The idea

ChessDNA separates truth from language:

1. **Code finds the facts.** Stockfish and a tested rule engine work out what is true in the position, such as "the knight on e4 can be captured for free".
2. **The AI explains them.** The language model turns those facts into a clear explanation or a helpful question.
3. **Code checks the answer.** Every chess claim is compared with the facts. If a claim fails, the AI gets one more try. After that, you see the plain facts instead.

## Planned features

| Feature | What it does | Status |
|---|---|---|
| Game import | Loads your finished blitz and rapid games from Lichess | Planned |
| Mistake finder | Finds the moves that cost you the most | Planned |
| Checked explanations | Explains mistakes using verified facts only | Planned |
| "Why not this move?" | Plays the refutation on a side board | Planned |
| Weakness profile | Shows which mistakes repeat, and when | Planned |
| Similar mistakes | Links today's error to earlier games | Planned |
| Human view | Estimates how many players at your rating find a move | Planned |
| Puzzle training | Picks puzzles for your weaknesses | Planned |
| Socratic coach | Asks questions before showing the answer | Planned |

## How it works

```mermaid
flowchart LR
    A[Your Lichess games] --> B[Stockfish analysis]
    B --> C[Verified board facts]
    C --> D[AI explanation]
    D --> E{Every claim true?}
    E -->|Yes| F[You see the explanation]
    E -->|No, first time| D
    E -->|No, second time| G[You see the plain facts]
```

Details are in the [architecture document](docs/architecture.md).

## Results

Nothing has been measured yet. This table will show results with links to methods and limitations.

| Question | Result |
|---|---|
| How often does the coach make a false claim, compared with a plain AI? | Not measured yet |
| How well does it recognize tactical motifs in real games? | Not measured yet |
| Are its blunder probabilities accurate? | Not measured yet |
| Do its puzzles match weaknesses better than popular puzzles? | Not measured yet |

## Technology

| Area | Tools |
|---|---|
| Backend | Python 3.12, FastAPI, PostgreSQL with pgvector, Redis, RQ |
| Chess | Stockfish 19, python-chess, Maia-2 |
| Machine learning | LightGBM, scikit-learn, PyTorch, MLflow, DuckDB |
| Language model | Groq free tier or a local model through Ollama |
| Frontend | Next.js, TypeScript, chessground |
| Operations | Docker Compose, GitHub Actions, AWS |

## Getting started

There is no code to run yet. Installation steps will be added with the first development phase.

## Documentation

| Document | Content |
|---|---|
| [Project plan](PROJECT_PLAN.md) | Roadmap from empty repository to release |
| [Progress](PROGRESS.md) | What is done and what comes next |
| [Architecture](docs/architecture.md) | Components and data flow |
| [Decisions](docs/decisions.md) | Why it is built this way |
| [Learning guide](docs/learning.md) | Concepts behind the project |
| [Testing](docs/testing.md) | How it is verified |

## Fair play and privacy

- ChessDNA is designed for **finished games only**. It will not help during live games.
- It will use public Lichess games and will not store the names of your opponents.
- You will be able to export and delete your data.
- The language model provider will receive board facts and your messages to the coach, but not your username.

## License

ChessDNA will be released under GPL-3.0. The license file is added together with the first code.

## Credits

ChessDNA builds on the work of others:

- [Lichess](https://lichess.org): open game and puzzle data (CC0), API, and the chessground board
- [Stockfish](https://stockfishchess.org): chess engine
- [Maia-2](https://github.com/CSSLab/maia2): human move prediction by the University of Toronto's CSSLab
- [python-chess](https://github.com/niklasf/python-chess): chess rules in Python

ChessDNA is an independent project and is not affiliated with Lichess.
