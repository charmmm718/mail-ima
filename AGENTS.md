# AGENTS.md

## Cursor Cloud specific instructions

This repository (`mail-ima`) is a **static image asset repository** for MiniMax email marketing. It contains only PNG/WebP image files — there is no application code, no build system, no dependencies, no tests, and no lint configuration.

### Repository contents

| File | Format | Dimensions | Description |
|------|--------|------------|-------------|
| `logo.png` | PNG | 804x210 | MiniMax company logo |
| `minimax_brand.png` | PNG | 1920x1082 | Brand marketing image ("Intelligence with Everyone") |
| `footer.png` | WebP (despite .png extension) | 800x256 | Email footer with logo and social icons |

### Development notes

- **No dependencies to install** — no `package.json`, `requirements.txt`, or similar.
- **No build/lint/test commands** — this is purely a static asset store.
- **`footer.png` is actually WebP format** despite the `.png` extension. Most image viewers and browsers handle this transparently.
- To preview assets locally, serve the directory with any HTTP server (e.g., `python3 -m http.server 8080`) and open the images in a browser.
