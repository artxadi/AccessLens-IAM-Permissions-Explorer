# AccessLens — IAM Permissions Explorer

AccessLens is a front-end prototype for investigating excessive and unused cloud identity permissions across AWS, Azure and Google Cloud.

## Three core screens
1. **IAM Overview** — summarize sample identity risk and prioritize findings.
2. **Permissions Explorer** — search and filter identities, inspect access and review evidence.
3. **Identity Details & Remediation** — compare current access with a least-privilege draft, request owner approval and inspect audit history.

> **Prototype limitation:** This project uses fictional local data only. It does not connect to cloud providers, calculate production risk, persist approvals or change permissions.

## Run locally
No build step or package installation is required. Open index.html in a browser, or run `python -m http.server 8000` and visit http://localhost:8000.

## GitHub Pages deployment
1. Open repository Settings → Pages.
2. Select Deploy from a branch.
3. Choose main and /(root), then save.
4. Wait for GitHub Pages to publish the site.

## Interactions
- Overview, Permissions Explorer, Identity Details, Access Reviews and Audit Log navigation.
- Search and provider, risk and activity filters.
- Identity details and illustrative policy comparison.
- Policy preview and local approval request workflow.
- Sample findings CSV export.

## Security notes
- Sample records are fictional.
- Never commit cloud credentials, API keys or real customer data.
- Approval records are session-only.
- Proposed policies must not be applied without telemetry validation, exact resource scoping, owner review, security approval and change controls.
- Production requires authentication, tenant isolation, server-side authorization, provider integrations, persistence and immutable audit logging.

## Project files
index.html, styles.css, app.js, README.md, LICENSE, .gitignore, .nojekyll and the docs folder.
