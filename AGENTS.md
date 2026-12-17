# AGENTS.md: Exam Studio (`cert-dump-dl`)

Briefing for an AI assistant opening this repo (written 2026-12-17). If code and this file disagree, the code wins; fix this file in the same change.

## Start here
- **What it is:** a Dockerised CLI that turns exam question pages into interactive study material (HTML with collapsible answers and discussions, JSON).
- **Stack / layout:** `app/` (`main.py`, `classify.py`, `generators/`, `requirements.txt`), `Dockerfile`, `docker-compose.yml`, `output/` (a few generated sample banks are tracked on purpose; everything else under `output/` is git-ignored).
- This repo is one of the owner's homelab projects (GitHub `Nissaar/<name>`). The whole homelab is documented in the private repo `Nissaar/self-hosted` (`AGENTS.md` root map, `docs/ARCHITECTURE.md`, `docs/OPERATIONS.md`); you do not need it to work here.
- **Checks before a PR (CI runs the same):** `pip check` and `docker build -t cert-dump-dl:pr .` (workflow `PR validation`).
- The question banks are third-party content: do not add new ones to git, quote or summarise them; work on the code only.

## Rules (always)
- **No private details in this public repo or its PRs**: no server IPs or hostnames, SSH details, env-file paths, tokens, DSNs, recovery codes, tailnet names. Use placeholders. Real values live outside git.
- Stage files by name (`git status --short` first, never `git add -A`); no signature or attribution lines in commits, PRs or release notes; keep commit titles plain.
- Everything must stay free: no new paid service, no new hosted dependency without the owner's say.
- Floating image tags are the owner's decision (no pinning).
- Docs change in the same PR as the code: this file and `README.md` must stay true.
- `Mirror to GitLab` may show red: GitLab refuses the force-push to its protected branch. It says nothing about your change; do not "fix" it in code.
