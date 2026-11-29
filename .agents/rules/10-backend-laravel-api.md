---
# Load this rule automatically only when working on files inside /backend
trigger: glob
globs: backend/**/*
---

# Backend Rules: Laravel JSON API (`/backend`)

## Routing, CORS & Cross-Domain Policy
- Define all public routes under `/api/v1/` in `routes/api.php`. Do not create Blade views, session-based web routes, or public admin endpoints.
- Validate every request payload with a dedicated Laravel `FormRequest` enforcing strict max character limits.
- Lock `config/cors.php` `allowed_origins` strictly to `[env('FRONTEND_URL')]` (for example `https://christophercomillas.is-a.dev`; never `*` in production), allow only `GET, POST, OPTIONS`, and set `'supports_credentials' => false` because the `.is-a.dev` frontend and `portfolio-api.dynamicdevsolutions.cloud` API are cross-site origins that do not use session cookies.

## Cloudflare Real Client IP & Trusted Proxies
- Never use a blind wildcard `trustProxies(at: '*')` on an exposed origin—attackers reaching the Oracle Cloud IP directly can spoof `X-Forwarded-For` to bypass rate limits and corrupt `visitor_hash`.
- Configure trusted proxies explicitly in `bootstrap/app.php` using only your reverse-proxy IPs or Cloudflare's official IP ranges (for example via `monicahq/laravel-cloudflare` with scheduled `cloudflare:reload`) so `$request->ip()` always resolves to the true client IP behind Nginx and Cloudflare.

## Visitor Tracking (`POST /api/v1/visits`)
- Apply `throttle:30,1` per real client IP.
- Drop requests whose `User-Agent` matches common crawlers/scripts (`bot`, `crawler`, `spider`, `headless`, `curl`, `wget`, `python-requests`) without writing to MariaDB.
- Compute `visitor_hash` as:
  `hash('sha256', $request->ip() . '|' . $request->userAgent() . '|' . now()->format('Y-m-d') . config('app.key'))`
- Capture optional `CF-IPCountry` header (2-char nullable) and return `204 No Content`.

## Contact Endpoint (`POST /api/v1/contact`)
- Apply `throttle:3,10` per real client IP.
- Honeypot rule: if `website_url` is non-empty, return `200 OK` silently without saving or sending notifications.
- Verify Cloudflare Turnstile server-side when `TURNSTILE_SECRET_KEY` is configured; allow bypass only in `local`/`testing` environments.
- **Persist-first guarantee:** Insert into `contact_messages` inside MariaDB *before* attempting email or webhook notification. Catch and log notification errors so a mail outage never causes a failed submission or lost message.

## Database & Testing
- Every migration must target MariaDB compatibility with indexes on `ref_tag`, `visitor_hash`, and `created_at`.
- Every endpoint change requires PHPUnit/Pest feature tests covering happy paths, validation failures, bot filtering, honeypot traps, cross-domain CORS preflight, spoofed `X-Forwarded-For` real-IP handling, and rate limits.
