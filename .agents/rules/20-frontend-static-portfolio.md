---
# Load this rule automatically only when working on files inside /frontend
trigger: glob
globs: frontend/**/*
---

# Frontend Rules: Static Portfolio (`/frontend`)

## Static Reliability & Graceful Degradation
- Core portfolio sections (hero, bio, case studies, skills, contact links) must render with zero blocking API requests.
- Visit tracking (`POST /api/v1/visits`) must fire asynchronously after initial paint using `fetch(..., { keepalive: true })` inside a silent `try/catch`. Skip firing when `navigator.webdriver === true`.
- Capture `?ref=` and `?utm_source=` query parameters on load and forward them as `ref_tag`.
- Contact section must always render a visible direct `mailto:` email address and LinkedIn URL alongside the form so recruiters can reach out even if the OCI API is unreachable.

## Spam Defense & Env Config
- Include an off-screen CSS-hidden honeypot input named `website_url` (`aria-hidden="true"`, `tabindex="-1"`, `autocomplete="off"`).
- Gate Cloudflare Turnstile behind `VITE_TURNSTILE_SITE_KEY` so local development works without production keys.
- Read API base URL exclusively from `VITE_API_BASE_URL` (never hardcode OCI IPs or production domains).

## GitHub Pages & Visual Standards
- Ensure builds emit `.nojekyll` and an SPA fallback (`404.html` or pre-rendered routes) plus complete Open Graph and Twitter Card meta tags.
- Follow crisp, restrained engineering typography with high contrast and clean whitespace. Avoid generic AI-slop aesthetics (no purple/neon gradients, no heavy glassmorphism, no floating soft drop shadows, no gratuitous scroll animations).
