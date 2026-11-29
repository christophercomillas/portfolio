---
# Load this rule automatically when working on /infra or GitHub Actions workflows
trigger: glob
globs: infra/**/*,.github/workflows/**/*
---

# Infrastructure & Monorepo CI/CD Rules (`/infra` & `.github/workflows/`)

## Path-Isolated Monorepo Workflows
- Never combine frontend and backend deployments into a single workflow. Maintain two independent files:
  1. `.github/workflows/deploy-frontend.yml`:
     - Trigger only on `push` to `main` matching `paths: ["frontend/**", ".github/workflows/deploy-frontend.yml"]` plus `workflow_dispatch`.
     - Run build commands with `working-directory: ./frontend`.
     - Pin Node 24-compatible Pages actions: `actions/configure-pages@v6`, `actions/upload-pages-artifact@v5` (with `path: "./frontend/dist"` and `include-hidden-files: true` for `.nojekyll`), and `actions/deploy-pages@v5`.
     - Grant least-privilege permissions (`contents: read`, `pages: write`, `id-token: write`).
     - Inject `VITE_API_BASE_URL` (`https://portfolio-api.dynamicdevsolutions.cloud`) and `VITE_TURNSTILE_SITE_KEY` from GitHub Repository Variables (`vars.*`).
  2. `.github/workflows/deploy-backend.yml`:
     - Trigger only on `push` to `main` matching `paths: ["backend/**", ".github/workflows/deploy-backend.yml"]` plus `workflow_dispatch`.
     - Gate deployment on passing `php artisan test` inside `working-directory: ./backend`.
     - Sync **only** `./backend` to Oracle Cloud via `rsync` over SSH using GitHub Secrets (`OCI_HOST`, `OCI_USER`, `OCI_SSH_KEY`, `OCI_DEPLOY_PATH`), strictly excluding `.env`, `storage/`, `vendor/`, and `tests/` from `--delete`.
     - Run post-deploy commands over SSH: `composer install --no-dev --optimize-autoloader`, `php artisan migrate --force`, `php artisan optimize`, and `php-fpm` reload.
- Changes in `design/**`, `infra/**`, `.agents/**`, and `.specify/**` must NEVER trigger automatic deployments.

## Nginx & Cloudflare Proxy (`portfolio-api.dynamicdevsolutions.cloud`)
- Target the isolated subdomain `portfolio-api.dynamicdevsolutions.cloud` (reserve `api.dynamicdevsolutions.cloud` for future company workloads).
- Enforce HTTPS/TLS using Cloudflare Full (Strict) with a Cloudflare Origin Certificate or Let's Encrypt Certbot.
- When Cloudflare proxy is active, configure `real_ip_header CF-Connecting-IP;` paired strictly with Cloudflare's official IP ranges (`set_real_ip_from`).
- Set `client_max_body_size 16k;` and baseline security headers (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`).

## MariaDB, Env & OCI Firewall Hardening
- Enforce `bind-address = 127.0.0.1` in MariaDB so port `3306` is reachable only locally or via SSH tunnel.
- Document OCI VCN Security List and `ufw` rules exposing only ports `80` and `443` publicly (ideally restricted to Cloudflare IP ranges) and restricting SSH (`22`).
- Keep `backend/.env.example` aligned with `APP_URL=https://portfolio-api.dynamicdevsolutions.cloud`, `FRONTEND_URL=https://christophercomillas.is-a.dev`, and `DB_HOST=127.0.0.1`.