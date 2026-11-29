<!--
Sync Impact Report (Temporary — remove this HTML comment before committing)
- Version change: template (unratified) -> 1.0.0 (initial ratification)
- Principles ratified (7):
  - I. Decoupled Monorepo Architecture
  - II. Feature-by-Feature Delivery
  - III. Human-in-the-Loop Manual Command Execution (Ubuntu WSL 2)
  - IV. Public Monorepo Secret & Privacy Hygiene (NON-NEGOTIABLE)
  - V. Cross-Domain & Cloudflare Proxy Security
  - VI. Isolated Path-Filtered CI/CD
  - VII. Visual & Engineering Craft (Design-First Agent Workflow)
- Added sections:
  - Infrastructure & Technology Constraints
  - Development Workflow & Quality Gates
- Removed sections: None (all template placeholders replaced with concrete rules)
- Placeholders resolved from repo context:
  - [your-github-username].github.io -> christophercomillas.github.io
  - https://[yourname].is-a.dev -> https://christophercomillas.is-a.dev
  - anti-slop -> antislop UI/UX skill suite (matching installed .agents/skills/antislop*)
- Deferred TODOs: None
-->

# christophercomillas.github.io Constitution

## Core Principles

### I. Decoupled Monorepo Architecture

The single public GitHub repository (`christophercomillas.github.io`) MUST enforce strict
boundary isolation across `/design` (research brief, design system, and standalone zero-build
HTML/CSS/JS prototypes excluded from CI/CD), `/frontend` (static portfolio hosted on GitHub Pages
at `https://christophercomillas.is-a.dev`), `/backend` (Laravel JSON-only REST API deployed to
Oracle Cloud Free Tier Ubuntu + Nginx + PHP-FPM + MariaDB at
`https://portfolio-api.dynamicdevsolutions.cloud`), `/infra` (Nginx configs, MariaDB hardening,
and operator runbooks), and `.github/workflows/`. Code and configuration MUST NOT be imported
across `/frontend` and `/backend`. Core portfolio content (bio, experience, skills, and case
studies) MUST remain 100% static inside `/frontend` with zero runtime database dependencies so
the site degrades gracefully if Oracle Cloud is unreachable. `/backend` MUST expose only
`POST /api/v1/visits`, `POST /api/v1/contact`, and `GET /api/v1/health`; Blade views, session
routes, and public admin or record-dump `GET` endpoints are strictly forbidden. Stored records
MUST be inspected privately over an SSH tunnel to MariaDB (`127.0.0.1:3306`).

### II. Feature-by-Feature Delivery

Development MUST proceed strictly one Spec Kit feature specification at a time
(`/speckit-specify` -> `/speckit-clarify` -> `/speckit-plan` -> `/speckit-tasks` ->
`/speckit-analyze` -> `/speckit-implement` -> `/speckit-converge`). Each feature cycle MUST
remain scoped exclusively to its own specification and MUST NOT scaffold, pre-build, or leak
implementation details for upcoming features ahead of their dedicated spec.

### III. Human-in-the-Loop Manual Command Execution (Ubuntu WSL 2)

The repository owner personally executes terminal commands (`composer`, `npm`, `npx`,
`php artisan`, `git`, `ssh`, `rsync`, `curl`, migrations, builds, and test suites) inside Ubuntu
WSL 2 bash. Agents MUST NOT execute terminal or shell commands automatically unless the user
explicitly instructs them to run a specific command in the current turn. Whenever a workflow
requires shell execution, agents MUST write or update the workspace files first, output the exact
copy-pasteable Ubuntu WSL bash command(s) with a one-line explanation of purpose and expected
success output, and pause until the user runs them and shares the output.

**Scoped QA Exception:** Only when the user explicitly invokes `/verify-portfolio` are the
delegated `api-test-runner` and `frontend-e2e-tester` subagents authorized to run read, build,
and test commands inside their isolated sandbox (`commandExecutionPolicy: sandbox`). All other
agents, skills, and workflows MUST remain strictly manual.

### IV. Public Monorepo Secret & Privacy Hygiene (NON-NEGOTIABLE)

Because GitHub Free Pages requires this monorepo to remain public, real `.env` files,
`.agents/mcp_config.json`, private SSH deploy keys, TLS certificates, Cloudflare or Turnstile
secrets, real server credentials, and raw database dumps MUST NEVER be committed anywhere in the
repository tree (including `.specify/` specifications and `.agents/` files). Sanitized
templates (`.env.example`, `.agents/mcp_config.example.json`) MUST contain placeholders only.
For visitor privacy, the backend MUST NEVER store or log raw visitor IP addresses in MariaDB or
application logs; visitor IPs MUST be hashed with a daily rotating server-side salt (`sha256`
`visitor_hash`).

### V. Cross-Domain & Cloudflare Proxy Security

`backend/config/cors.php` MUST lock `allowed_origins` strictly to `[env('FRONTEND_URL')]`
(`https://christophercomillas.is-a.dev` in production; never `*`), restrict `allowed_methods` to
`GET`, `POST`, and `OPTIONS`, and enforce `'supports_credentials' => false`. `backend/bootstrap/app.php`
MUST NEVER use a blind wildcard `trustProxies(at: '*')` on an exposed origin; Nginx MUST pair
`real_ip_header CF-Connecting-IP;` with Cloudflare's official `set_real_ip_from` IP ranges, and
Laravel MUST configure trusted proxies explicitly via `TRUSTED_PROXIES`.

### VI. Isolated Path-Filtered CI/CD

The repository MUST maintain two independent, path-filtered GitHub Actions workflows:
- `.github/workflows/deploy-frontend.yml` MUST trigger only on `frontend/**` and itself, inject
  only environment-varying public variables (`VITE_API_BASE_URL`, `VITE_TURNSTILE_SITE_KEY`) from
  `vars.*`, ensure `.nojekyll` and `404.html` static guards, and publish only `./frontend/dist`
  to GitHub Pages.
- `.github/workflows/deploy-backend.yml` MUST trigger only on `backend/**` and itself, gate
  deployment behind `php artisan test` running against an ephemeral MariaDB service, sync only
  `./backend` to Oracle Cloud via `rsync` over SSH (excluding `.env`, `.env.*`, `storage/`,
  `vendor/`, and `tests/`), pull SSH credentials exclusively from `secrets.*`, and clean up
  temporary SSH key material unconditionally (`if: always()`).

Changes under `design/**`, `infra/**`, `.agents/**`, `.specify/**`, and `docs/**` MUST NEVER
trigger automatic production deployments.

### VII. Visual & Engineering Craft (Design-First Agent Workflow)

Portfolio interfaces MUST demonstrate deliberate visual craft: sharp typography, WCAG 2.1 AA+
contrast, generous whitespace, responsive layouts down to mobile, graceful offline API
degradation with visible `mailto:` and LinkedIn contact fallbacks, and zero generic "AI-slop"
aesthetics (no purposeless purple/neon gradients, no heavy glassmorphism, no uniform floating
drop shadows, no fabricated metrics or placeholder buzzwords). `recruiter-ux-researcher` and
`portfolio-ui-designer` (backed by the installed `antislop` UI/UX skill suite — `antislop`,
`antislop-ui`, `antislop-copywriting`, `antislop-human`, `antislop-layoutmobile` — and
`frontend-design`) MUST lead visual direction and pure HTML/CSS/JS prototyping in
`/design/prototypes/` before production frontend implementation, and remain callable anytime as
Main Agents or subagents via `/refresh-frontend-design` for future UI updates.

## Infrastructure & Technology Constraints

- **Frontend Hosting & Domain:** Static output built with Node 24 and published via GitHub
  Actions (`actions/deploy-pages`) to `https://christophercomillas.is-a.dev`. The custom domain
  is managed in GitHub Repository Settings -> Pages (no `CNAME` file required). Public static
  identity metadata (canonical site URL, fallback contact email, LinkedIn URL) MUST live in
  `/frontend` static config rather than CI variables so production builds never ship `undefined`
  fallbacks.
- **Backend & Database Runtime:** Laravel JSON API running on PHP 8.5 (`php8.5-fpm`) behind
  Nginx with Cloudflare Full (Strict) TLS and `client_max_body_size 16k;`. Local Ubuntu WSL uses
  MariaDB `10.6.x` while CI (`deploy-backend.yml`) and Oracle Cloud production run MariaDB
  `11.8` LTS (`11.8.6`); Laravel's database configuration MUST explicitly set
  `utf8mb4_unicode_ci` collation so migrations stay 100% compatible across both versions. MariaDB
  MUST bind strictly to `127.0.0.1:3306` and never expose port `3306` publicly.
- **Abuse & Bot Defense:** `POST /api/v1/visits` MUST filter bot `User-Agent` strings without
  writing rows and enforce `throttle:30,1`. `POST /api/v1/contact` MUST validate inputs via a
  Laravel `FormRequest`, silently return `200 OK` without a DB write when the hidden
  `website_url` honeypot field is populated, verify Cloudflare Turnstile tokens when configured,
  persist submissions to `contact_messages` even if outbound mail delivery fails, and enforce
  `throttle:3,10`.

## Development Workflow & Quality Gates

- **Spec Kit Tooling:** Spec Kit (`v1.3.2`) is configured for Antigravity (`agy`) with Bash
  helper scripts (`.specify/scripts/bash/*.sh`). Spec Kit's generated skills under
  `.agents/skills/speckit-*/` MUST NEVER be manually edited or overwritten; custom skills MUST
  live under distinct non-`speckit-` folders.
- **Design & Spec Gates:** Before implementing any feature, `spec.md`, `plan.md`, and `tasks.md`
  MUST pass Constitution Checks and `/speckit-analyze` with zero unresolved `CRITICAL` findings.
  Visual changes MUST be reviewed in Chrome via `/design/prototypes/` before translating to
  `/frontend`.
- **Pre-Release Verification Gate:** Before merging to `main` or deploying, run
  `/verify-portfolio` (dispatching `api-test-runner`, `frontend-e2e-tester`, and read-only
  `security-infra-auditor`) and verify JSON contract parity across `/frontend` fetch calls and
  `/backend` `FormRequest` validation rules, followed by `/speckit-converge` until converged.

## Governance

This constitution supersedes all ad-hoc practices and agent prompts across the repository. All
feature specifications, implementation plans, code reviews, and pull requests MUST verify
compliance with Principles I through VII; any justified exception MUST be explicitly recorded in
the feature plan's Complexity Tracking table before implementation. Amendments to this
constitution MUST be executed via `/speckit-constitution`, include a clear rationale, and follow
semantic versioning:
- **MAJOR (`X.0.0`)**: Backward-incompatible principle removals or governance redefinitions.
- **MINOR (`x.Y.0`)**: New principles, sections, or materially expanded mandatory guidance.
- **PATCH (`x.y.Z`)**: Clarifications, wording refinements, or typo fixes without semantic change.

Use `.agents/rules/00-workspace-guardrails.md` as the always-on runtime enforcement companion to
this constitution.

**Version**: 1.0.0 | **Ratified**: 2026-11-29 | **Last Amended**: 2026-11-29
