# attestto.id

Personal identity surface for Attestto Ark. Single static landing page hosted on GitHub Pages.

- **Domain:** attestto.id (Cloudflare DNS, GitHub Pages hosting)
- **Stack:** plain HTML/CSS/JS, EN/ES via shared `/assets/js/i18n.js` loader
- **Sister sites:** [attestto.org](https://attestto.org) (project), [verify.attestto.com](https://verify.attestto.com) (verifier), [mobile.attestto.com](https://mobile.attestto.com) (PWA)

## Positioning

- `attestto.org` = the **project / institution** (Ark, governance, patrons, downloads)
- `attestto.id` = the **person's identity surface** (what *you* get, why it's yours, how to claim one)

## Deploy

Push to `main`. GitHub Pages auto-builds. CNAME = `attestto.id`.

## Roadmap

- v1 (now): single landing page
- v2: identity resolver — `attestto.id/<name>` resolves did:sns / did:web to a public profile
