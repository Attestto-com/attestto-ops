# attestto-ops — Operating Rules

Public repo, part of **Attestto Open**. Reproducible operations runbooks: EN + ES + a Claude automation prompt per setup. Tracks all public ops/DevOps efforts.

## Rules
- **Public + sanitized — NON-NEGOTIABLE.** NEVER commit secrets, tokens, API keys, server/channel/org IDs, admin URLs, account emails, or any internal admin detail. Runbooks describe the *method* for any project, not our specific accounts. Internal specifics live in the internal OPS Confluence, never here. A runbook must be safe for a stranger to follow for their own project.
- **Bilingual.** Every runbook ships `README.en.md` + `README.es.md`, kept in sync.
- **Automatable.** Every setup ships a `CLAUDE-PROMPT.md` — a paste-ready prompt to reproduce/automate it.
- **Least-privilege by default** in every runbook (no "grant Admin" shortcuts).
- **Attestto** spelling (double-t twice). **No em-dashes** in public docs.
- **No "Co-Authored-By"** in commits.
- One folder per setup; track work as **GitHub Issues** here.
