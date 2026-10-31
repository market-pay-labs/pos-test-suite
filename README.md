# POS Integration Test Suite

A single-file, static, client-side tool for testing Pay On Site (POS) integrations.

**Live site:** https://pos-test-suite.market-pay.com/

## About

- **Fully client-side.** No backend, no server, no build step. The entire app is `index.html`.
- **No secrets.** This repository is public and contains no API keys, tokens, or credentials.
- **State is local.** Test results live in the browser via `localStorage`. Exception: the optional assistant chat panel sends the conversation (and the selected test context) to an external chat proxy (`CHAT_PROXY` in `index.html`).
- **One external dependency:** the [`marked`](https://github.com/markedjs/marked) Markdown library, loaded at runtime from the jsDelivr CDN, plus Google Fonts. Everything else is self-contained.

## Hosting

Served by GitHub Pages from the `main` branch, root (`/`) folder. `index.html` is the site root.
A `.nojekyll` file is present so GitHub Pages serves files with underscores in their paths verbatim (Jekyll processing disabled).
