# NO THANKS

An early site for NO THANKS: an alcohol-free brewer and culture project.

## Site

This is a static site built with HTML, CSS, and a small amount of JavaScript. Cloudflare Workers serves the static assets directly from this repository.

- `index.html` — page content and original can illustrations
- `styles.css` — responsive visual system
- `script.js` — navigation and small interface details
- `wrangler.jsonc` — Cloudflare Workers static-assets configuration

## Hosting

The `no-thanks` Cloudflare Worker is connected to this GitHub repository. Pushes to `main` trigger an automatic Cloudflare build and deployment. The initial public address is the Worker’s `workers.dev` URL; a custom domain can be connected once one is selected.

## Direction

NO THANKS is built around an enduring commitment: the company will only make non-alcoholic drinks. Its voice should make choosing not to drink feel social and expansive, without lecturing or asking people to explain themselves.

The visual identity and packaging shown here are early original explorations. The German anti-nuclear sticker is a historical inspiration for the idea of a direct refusal; its artwork and composition are not used here.
