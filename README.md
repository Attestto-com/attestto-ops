# attestto-ops

Public, reproducible operations runbooks for Attestto's public infrastructure.

Each runbook shows **how a setup works and how to replicate it** for any project, in **English and Spanish**, plus a **`CLAUDE-PROMPT.md`** you can paste into Claude to automate the replication.

Part of **Attestto Open**: we run in the open. If it is public infrastructure, the how-to is public.

## What lives here
One folder per setup (e.g. `github-discord-bot/`), each with:
- `README.en.md` + `README.es.md` — the runbook (how it works, how to replicate)
- `CLAUDE-PROMPT.md` — a paste-ready prompt to reproduce or automate the setup

Work is tracked as **GitHub Issues** on this repo (public efforts, public repo).

## No secrets, ever
These runbooks are the **method**, never our **secrets**. Never commit tokens, API keys, server/org IDs, admin URLs, or account details. Our specific credentials and admin surfaces live in the internal ops docs, not here. A runbook must be safe for a stranger to follow for their own project.
