> **TEST REPO — scheduled for deletion (2026-12-13).** This was a PlayPulse demo customer agent used for a one-off live showcase. The showcase is preserved in the PlayPulse repo (docs/demo.html) and the agent source in examples/agents/. This repository will be deleted; do not fork or depend on it.

# Acme Fintech Support — Sentiment Watch

A sample customer agent built on [PlayPulse](https://github.com/srikanthlogic/PlayPulse) (the Google Play sentiment API). Demo customer org: `acme-fintech-support` — this repository is that customer's agent codebase, with its own OpenCode session (see `opencode.json` / `AGENTS.md`) and a live showcase at <https://srikanthlogic.github.io/acme-fintech-support-agent/>.

## What it does

Watches a payments app (PhonePe, IN/en): pulls the newest 1- and 2-star reviews, clusters complaint themes from the text, checks developer-reply coverage, and writes a support queue ranked by thumbs-up.

Calls made per run: GET /v2/me/credits · GET /v2/apps/com.phonepe.app (store histogram) · GET reviews?score=1 · GET reviews?score=2 — about 3 credits per run.

The API returns review text, scores and listing metadata; any sentiment interpretation happens in this repo's code. Reviewer names are never written to reports.

## Run it

No dependencies — Node >= 22 built-ins only (`fetch`, no install step).

```bash
export PLAYPULSE_API_KEY=gpa_<prefix>_<secret>   # never commit this
node agent.mjs --dry-run   # prints the plan, makes no API calls
node agent.mjs             # live run; writes showcase/sentiment-watch-acme.md + appends telemetry.jsonl
```

Behaviour contract (from PlayPulse's agent guide at https://gplayapiv2.fly.dev/llms.txt): check `GET /v2/me/credits` first; on 402 stop and report the balance (never retry-loop); on 429/504 honour `Retry-After` with backoff; errors are never charged by the ledger.

## Outputs

- `showcase/sentiment-watch-acme.md` — the agent's live run report (also rendered as the GitHub Pages showcase in `index.html` at the repo root; regenerate with PlayPulse's `examples/agents/build-showcase.mjs`)
- `showcase/telemetry.jsonl` — per-call telemetry: path, status, latency, credits charged (from `X-Credits-Charged`), attempt number. No keys or reviewer identity.

## License

MIT (this customer agent code). The PlayPulse API service it calls is AGPL-3.0-only; see its repository for terms.
