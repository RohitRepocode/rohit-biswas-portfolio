# Rohit Biswas — Software Developer Portfolio

A responsive, static portfolio website built from the information in the supplied resume.

## Run locally
You can open `index.html` directly, or run a local server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Publish with GitHub Pages
1. Create a GitHub repository named `rohit-biswas-portfolio` (or another name).
2. Upload the contents of this folder to the repository root.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select `main` and `/ (root)`, then Save.
6. GitHub will show the public URL after deployment completes.

For a custom domain, configure it in the same Pages settings and follow GitHub's DNS instructions. Enforce HTTPS when available.

## Security and privacy checklist
- This site is static: it has no server, database, login, API keys, passwords, or environment secrets.
- Never commit `.env` files, private keys, access tokens, database credentials, or confidential employer source code.
- Public portfolio pages are searchable and copied by others. Review all contact details before publishing.
- Your phone number is intentionally omitted. The email address shown is from your resume; change it if you prefer a separate professional email.
- Project descriptions are high-level and generalized. Do not add screenshots, URLs, architecture diagrams, records, or metrics that your employer has not authorized you to disclose.
- Do not add a contact form unless you choose a reputable form provider and configure spam protection. A `mailto:` link avoids collecting form submissions on this site.
- Keep dependencies minimal; this starter uses no JavaScript packages or third-party runtime scripts. Google Fonts is an optional external font request; remove the font links in `index.html` to avoid that request.
- Before publishing, verify the wording, dates, metrics, education status, and project permissions.

## Personalize before going live
Search `index.html` for `Rohit Biswas`, `brohit811@gmail.com`, and the project descriptions. Add verified GitHub/LinkedIn links only after you have the correct profile URLs. Do not invent links or claim a public demo where none exists.

## Suggested next technical showcase
Add one separate, original demo repository (not employer code): a Spring Boot REST API with JWT authentication, RBAC, validation, PostgreSQL, Flyway migrations, OpenAPI, unit/integration tests, Docker Compose, and a README architecture diagram. Use synthetic data and sample secrets only.
