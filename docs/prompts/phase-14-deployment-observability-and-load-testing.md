# ChessDNA, Phase 14: Deployment, Observability and Load Testing

## 1. Your role
Senior DevOps engineer who runs small systems cheaply, safely and simply.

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
Phases 0 to 13 are complete: the product runs locally with Compose, login works, and CI is green. Nothing is deployed.

## 4. Objective
Put ChessDNA on the internet at no cost, make problems visible, and find its limits before users do. Real users can start after this phase, so later phases get feedback.

## 5. Dependencies
- **Previous phases:** 13 is required. 7 to 12 are recommended
- **Existing files:** `compose.yaml`, Dockerfiles, CI
- **Libraries:** prometheus-client, locust
- **External services:** a new AWS account, a free subdomain, GitHub Container Registry
- **Environment variables:** all earlier ones, stored in a protected file on the server
- **Tools:** AWS CLI

## 6. Implementation requirements
- [ ] **14.1 Open the AWS account now, not earlier.** New customers get up to $200 in credits, and the free plan ends after six months or when credits run out. Set a budget alert at $20, turn on two-factor login, and do not use the root user for daily work.
- [ ] **14.2 Measure memory first.** Run the whole stack locally, note memory per container, and choose the instance from that. Price it in the AWS calculator for six months. PyTorch makes the analysis worker the largest part.
- [ ] **14.3 Create the server.** One EC2 instance with an encrypted disk. The security group opens only ports 80 and 443. Use AWS Session Manager instead of open SSH.
- [ ] **14.4 Write `compose.prod.yaml`:** Caddy for HTTPS, no public database ports, memory limits, restart rules, one analysis process, and images pinned by commit.
- [ ] **14.5 Automate deployment** in `.github/workflows/deploy.yml`. Build and push images, then deploy after manual approval. GitHub logs in to AWS with short-lived OIDC credentials, not saved keys. The order is: backup, migration, new containers, `/ready` check, and return to the old image if it fails.
- [ ] **14.6 Back up daily.** `pg_dump` to a private S3 bucket with deletion after 14 days. Restore one backup into an empty database and write down how long it took. Mention the 14 days on the privacy page.
- [ ] **14.7 Add your laptop as an extra worker (optional).** Connect it through a private network such as Tailscale. The server must work without it.
- [ ] **14.8 Add metrics** in `src/chessdna/metrics.py`, exposed only inside the server:

| Metric | Alert |
|---|---|
| Request time and errors by route | Over 2% errors for 5 minutes |
| Queue length and oldest job | Oldest job over 30 minutes |
| Analysis time per game, failed jobs | More than 5 failures an hour |
| LLM calls, fallback rate, verifier rejections | Fallback rate over 30% |
| Disk, memory, days until credits end | Disk over 80% |

- [ ] **14.9 Load test** with `load/locustfile.py` against a production-like stack, never against Lichess or Groq. Mix: 70% reading, 20% profile, 10% what-if. Increase users until the 95th percentile passes 1 second.
- [ ] **14.10 Improve one bottleneck.** Find it with metrics and `EXPLAIN`, fix it, and repeat the same test. Save both results in `docs/results/load-test.md`.
- [ ] **14.11 Write a runbook** `docs/runbook.md`: deploy, roll back, restore, rotate secrets, clear a stuck queue.

## 7. Files
**New files**

- `compose.prod.yaml`, `deploy/Caddyfile`, `deploy/deploy.sh`, `deploy/backup.sh`, `deploy/restore.sh`
- `deploy/prometheus.yml`, `deploy/alerts.yml`, `deploy/grafana/dashboard.json`
- `.github/workflows/deploy.yml`
- `src/chessdna/metrics.py`
- `load/locustfile.py`
- `docs/runbook.md`, `docs/results/load-test.md`, `docs/adr/0005-deployment.md`

**Modified files:** `src/chessdna/api/main.py`, `src/chessdna/jobs/worker.py`, `docker/*.Dockerfile`, `web/src/app/privacy/page.tsx`

**Generated artifacts:** container images, backups, load-test results

## 8. Constraints
- Total cost must stay within AWS new-customer credits. Ask before creating anything that costs money.
- One EC2 instance. No Kubernetes, RDS, load balancer or NAT gateway.
- No long-lived AWS keys in GitHub. Use OIDC.
- Never load test Lichess or Groq. Use fakes.
- The student creates the AWS account and approves each cloud change.

## 9. Interfaces and data contracts
- deploy/deploy.sh <git-sha>: backup, migrate, start, check /ready, roll back on failure
- deploy/backup.sh and deploy/restore.sh <file>
- GET /metrics, reachable only inside the server network
- Metric names start with chessdna_

## 10. Error handling
- A failed readiness check within 120 seconds restores the previous images.
- A failed backup stops the deployment and sends an alert.
- Scripts stop at the first error.

## 11. Tests
- **Smoke test after deployment:** `/ready` is 200, login works, and one game can be analyzed.
- **Rollback test:** deploy an image that fails `/ready`. The old version must return by itself.
- **Restore test:** row counts match after a restore.
- **Failure scenarios:** restart the server, kill a worker, fill the queue with 500 jobs.
- **Security check:** a port scan from outside shows only 80 and 443.
- **Metrics:** 50th, 95th and 99th percentile, requests per second and error rate by user count.
- **Commands:** `docker compose -f compose.prod.yaml config`, `uv run locust -f load/locustfile.py --headless -u 50 -r 5 -t 3m`

Avoid these mistakes:

- Opening the AWS account in January and losing the credits by July.
- Leaving Postgres or Redis open to the internet.
- A backup that nobody ever restored.
- Load testing on a burstable instance for one minute. CPU credits hide the real limit.
- Running a migration that the old version cannot work with, which makes rollback impossible.

## 12. Expected outputs
A public HTTPS deployment, deploy workflow, tested backups, dashboard, alerts, load report and runbook.

## 13. Acceptance criteria
- [ ] A friend can log in and analyze games on their own phone
- [ ] A push to `main` reaches production after one approval
- [ ] A backup was restored, with the time written down
- [ ] An alert reached you in a test
- [ ] The load report shows a limit, a bottleneck and a measured improvement
- [ ] AWS shows spending within credits, and the end date is in your calendar

## 14. Commands
    docker compose -f compose.yaml -f compose.prod.yaml config
    bash -n deploy/deploy.sh
    uv run pytest
    uv run locust -f load/locustfile.py --headless -u 50 -r 5 -t 3m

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
