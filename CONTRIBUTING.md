# Contributing to ARA 2833 — Time Chronicler · Coins

Thank you for helping this local-first, trilingual (EN/PT/ES) history and heritage agent grow.

## Principles
- **Local-first:** `index.html` works offline, no account, server, tracking or required network. Chronologies stay on device unless exported.
- **i18n parity:** strings and documents land in EN, PT and ES together; keep READMEs aligned and mirror guide/scenario sections.
- **Chronological honesty:** name every era system, show date ranges and *circa*, separate minting from loss/hoarding/collecting dates.
- **Sources:** timeline entries cite evidence; disputed chronologies are shown side by side, not silently merged.

## Development
1. Open `index.html` in a browser — no build step.
2. Run before committing:

   ```bash
   node tests/run.mjs
   ```

   It checks required files, README i18n parity and page references.
3. Small commits, semantic HTML, keyboard access and contrast preserved.

## Pull requests
Describe changes, languages updated, and paste the `node tests/run.mjs` result. CI runs the same command on push and pull requests.
