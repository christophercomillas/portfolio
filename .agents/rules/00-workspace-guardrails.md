---
# Load this rule on every turn regardless of which file is open
trigger: always_on
---

# Public Monorepo Architecture, Spec Kit & Guardrails

## Hard Boundaries & Public-Repo Hygiene
- Never read, create, or modify files outside this workspace root.
- Keep concerns strictly isolated across `/frontend`, `/backend`, `/infra`, and `.github/workflows/`. Do not import code or config across `/frontend` and `/backend`.
- **Public repository rule:** Because GitHub Free Pages requires this monorepo to be public, never commit `.env`, `.agents/mcp_config.json`, private SSH keys, Cloudflare/Turnstile secrets, real server credentials, or database dumps anywhere in the tree (including `.specify/` and `.agents/`).

## Manual Command Execution Policy (Human-in-the-Loop)
- **Do NOT execute terminal/shell commands automatically** (`composer`, `npm`, `npx`, `php artisan`, `git`, `ssh`, `rsync`, `curl`, migrations, builds, or test runs) unless the user explicitly says "run this command for me" in the current turn.
- You may read/search files and create/edit workspace code files freely. Whenever a step requires running a command in Ubuntu WSL, output the exact copy-pasteable bash command with a 1-line explanation of what it does and what success looks like, then **pause and wait** for the user to run it and paste the output before continuing.

## Spec-Driven Development (Feature-by-Feature)
- Follow the active `.specify/memory/constitution.md` and implement strictly **one feature spec at a time** (`/speckit-specify` -> `/speckit-plan` -> `/speckit-tasks` -> `/speckit-implement`). Do not scaffold or pre-build upcoming features ahead of their dedicated spec.
- Never manually edit or overwrite Spec Kit's generated skills under `.agents/skills/speckit-*/`. Keep custom skills under distinct non-`speckit-` folder names.

## Core Architecture Invariants
- **Decoupled monorepo:** `/frontend` is 100% static (GitHub Pages at `https://christophercomillas.is-a.dev`). `/backend` is a JSON-only Laravel API deployed independently to Oracle Cloud (`https://portfolio-api.dynamicdevsolutions.cloud`).
- **Zero runtime DB dependency for content:** Bio, experience, skills, and case studies live statically in `/frontend`. The API handles only `POST /api/v1/visits`, `POST /api/v1/contact`, and `GET /api/v1/health`.
- **No public admin surface:** Never scaffold an admin UI or public `GET` routes that dump `page_visits` or `contact_messages`. Stored records are inspected privately over an SSH tunnel to MariaDB (`127.0.0.1:3306`).
- **Privacy first:** Never store raw visitor IP addresses in MariaDB or application logs. Always hash IPs with a daily server-side salt.
