---
name: refresh-frontend-design
description: On-demand workflow to invoke recruiter-ux-researcher and portfolio-ui-designer anytime you want to audit, prototype, or update the portfolio frontend design or layout.
---

# Refresh Frontend Design (On-Demand)

Invoke this skill via `/refresh-frontend-design` whenever you want to research improvements, compare new pure HTML/CSS/JS visual prototypes, or update `/frontend`:

1. **Clarify target scope:** Confirm whether the user wants a full redesign, a new section/component, or targeted recruiter UX polish.
2. **Run Researcher (`recruiter-ux-researcher`):** Audit current `/frontend` (if built) or starting requirements, and update `/design/research-brief.md` with prioritized recruiter UX findings and a fresh palette/layout direction if requested.
3. **Run Designer (`portfolio-ui-designer` with `antislop` UI/UX suite + `frontend-design`):**
   - For major visual changes, generate or update lightweight pure HTML/CSS/JS mockups in `/design/prototypes/` and pause with `python3 -m http.server 8080 --directory design/prototypes` for side-by-side comparison.
   - Once the user approves a concept (or for targeted tweaks), apply the changes cleanly to `/frontend` without breaking static rendering, `VITE_API_BASE_URL` wiring, honeypot fields, or `mailto:` fallbacks.
4. **Pause for manual Ubuntu WSL preview:** Provide the exact `npm run dev` or `npm run build` command for the user to inspect locally before committing.
