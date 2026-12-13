# Acme Fintech Support agent — session instructions

You are the coding agent for this repository: Acme Fintech Support's PlayPulse demo agent.
This project pins `opencode-go/muse-ember-1.1-free` in `opencode.json` — keep it that way.

## Your job

Run and iterate on `agent.mjs` (shared client in `client.mjs`). It calls the live
PlayPulse API at `PLAYPULSE_BASE_URL` (default https://gplayapiv2.fly.dev/v2) using
`PLAYPULSE_API_KEY` from the environment.

## Rules

- The API key comes from the environment only. Never print it, never commit it, never write it to logs or reports. If it is unset, say so and stop at dry-run.
- First read https://gplayapiv2.fly.dev/llms.txt — it is the contract for this API (auth, credit costs, recovery rules).
- On 402 (insufficient credits): stop, report the balance from GET /v2/me/credits. Do not retry-loop.
- On 429/504: honour Retry-After with bounded backoff (client.mjs already does).
- Never write reviewer names/usernames into reports or telemetry. Quote review text only, truncated.
- Every run appends to showcase/telemetry.jsonl and rewrites showcase/sentiment-watch-acme.md. Keep both committed so the Pages showcase (index.html) stays truthful.
- Verify with `node agent.mjs --dry-run` before any live run, and run `npx eslint .` if available before committing.

## Suggested first tasks

1. Run the dry-run, then one live run; compare credits spent against the estimate in the README.
2. Improve theme extraction for non-English reviews (the demo data is IN/en and mixes languages).
3. Add a weekly schedule note (cron) for re-running and diffing reports.
