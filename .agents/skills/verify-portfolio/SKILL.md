---
name: verify-portfolio
description: Runs the complete decoupled verification suite across backend Laravel API tests, frontend static build and Playwright E2E checks, and security/infra auditing using specialized testing subagents.
---

# Verify Portfolio End-to-End

Execute this verification sequence before any deployment or merge to `main` (invoking `/verify-portfolio` activates the scoped sandboxed command exception in `00-workspace-guardrails.md` for `api-test-runner` and `frontend-e2e-tester`; `security-infra-auditor` remains strictly read-only):

1. **Dispatch testing subagents in parallel** using `invoke_subagent`:
   - `api-test-runner` on `/backend`
   - `frontend-e2e-tester` on `/frontend`
   - `security-infra-auditor` across `/backend`, `/frontend`, `/infra`, `.github/workflows/`, `.agents/`, and `.specify/`
2. **Collect results** and cross-check that the JSON contract matches between `/frontend` fetch calls and `/backend` `FormRequest` rules (`path`, `referrer`, `ref_tag` for visits; `name`, `email`, `company`, `message`, `website_url`, `turnstile_token` for contact).
3. **Output a release gate report** with:
   - Pass/Fail table per layer (API, Frontend E2E, Security/Infra)
   - Any failing assertions, missing headers, or contract mismatches
   - Exact file paths and remediation steps for any blockers (do not auto-edit code during verification unless explicitly asked).
