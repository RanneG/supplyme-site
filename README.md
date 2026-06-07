# SUPPLYME — marketing site

The public landing page for **SUPPLYME**, a personal business agent that turns
scattered email and messages into separate Telegram desks plus a weekly focus.

Static, single-page, no build step (Tailwind via CDN). Two pages:

- `index.html` — landing page
- `privacy.html` — privacy notice (linked from the request form)

## Run locally

```bash
open index.html          # quickest
# or serve it for a real URL:
npx --yes serve . -l 5173
```

## Deploy (GitHub Pages)

This repo deploys automatically via `.github/workflows/deploy.yml` on every push
to `main`. One-time setup: **Settings → Pages → Build and deployment → Source =
"GitHub Actions"**. The live URL is printed in the Action summary.

## Form

The "Request access" form posts to Formspree (`/f/xeeegyek`), which emails
submissions to the SUPPLYME owner. Fields: name, email, business, availability.

## Notes

- The product engine (MCP, RAG, tenant provisioning) lives in a separate private
  repo. This repo is **only** the public marketing site.
- `privacy.html` still contains `[LEGAL_ENTITY_TBD]` — replace with the registered
  trading name before relying on it legally. Retention defaults to 30 days.
- British English throughout. Monochrome black/white theme, Inter typeface.
