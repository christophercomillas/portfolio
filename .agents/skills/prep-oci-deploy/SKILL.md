---
name: prep-oci-deploy
description: Audits monorepo path-filtered CI/CD workflows, public-repo secret hygiene, and Oracle Cloud Nginx/MariaDB production configs for the portfolio monorepo.
---

# Prepare Monorepo Oracle Cloud + GitHub Pages Deployment

1. **Audit both GitHub Actions workflows (`.github/workflows/`):**
   - `deploy-frontend.yml`: confirm `paths` restricts execution to `frontend/**`, `working-directory` is `./frontend`, Pages actions are pinned to `@v6`/`@v5`/`@v5` with `include-hidden-files: true`, `VITE_API_BASE_URL` and `VITE_TURNSTILE_SITE_KEY` come from `vars.*`, and note that the custom domain (`christophercomillas.is-a.dev`) is managed in GitHub Repository Settings → Pages (no `CNAME` file required for `actions/deploy-pages`).
   - `deploy-backend.yml`: confirm `paths` restricts execution to `backend/**`, `php artisan test` runs against `mariadb:11.8` (matching OCI MariaDB `11.8.6` LTS, while keeping `utf8mb4_unicode_ci` collation for local WSL `10.6` compatibility) and gates deployment, `rsync` syncs only `./backend` while excluding `.env`, `storage/`, and `vendor/`, SSH credentials come solely from `secrets.*`, and the health smoke test guards against empty or trailing-slash `API_BASE_URL` values.
   - Confirm `infra/**`, `.agents/**`, and `.specify/**` trigger neither workflow.
2. **Audit `/infra` & Laravel production readiness:**
   - Verify Nginx vhost targets `portfolio-api.dynamicdevsolutions.cloud` with Cloudflare Full Strict TLS, `real_ip_header CF-Connecting-IP;`, Cloudflare `set_real_ip_from`, `client_max_body_size 16k;`, and security headers.
   - Confirm `backend/.env.example` documents `APP_ENV=production`, `APP_DEBUG=false`, `APP_URL`, `FRONTEND_URL`, `TURNSTILE_SECRET_KEY`, and `DB_HOST=127.0.0.1` with zero real secrets.
3. **Generate an operator runbook** listing exact commands for:
   - Setting GitHub Repository Variables and Secrets
   - Applying the Nginx vhost (`sudo nginx -t && sudo systemctl reload nginx`)
   - Smoke-testing `GET /api/v1/health`, CORS preflight `OPTIONS`, honeypot `POST /api/v1/contact`, and MariaDB local-only binding (`ss -tulpn | grep 3306`).
