---
name: add-case-study
description: Scaffolds a new recruiter-ready static project case study in /frontend with Open Graph metadata, architecture breakdown, and zero runtime database calls.
---

# Add Static Portfolio Case Study

When adding a new project to `/frontend`:

1. **Gather core engineering proof** before writing copy:
   - Problem statement and business/operational context
   - System architecture (components, data flow, stack)
   - Key technical trade-offs and constraints solved
   - Measurable impact or live demo / repository links
2. **Keep it 100% static:** Add the case study to the frontend's static data module or markdown content directory. Never add a backend database table or API call for case studies.
3. **Update recruiter metadata:** Ensure the case study route includes unique `<title>`, `<meta name="description">`, and Open Graph tags (`og:title`, `og:description`, `og:image`) so LinkedIn and Slack link previews render cleanly.
4. **Pause for manual static build verification:** Per the Manual Command Execution Policy, do not run `npm` automatically — provide the exact Ubuntu WSL build command (`cd frontend && npm run build`) so the user can verify zero build errors and confirm deep-link routing works with GitHub Pages (`404.html` or pre-rendered HTML).
