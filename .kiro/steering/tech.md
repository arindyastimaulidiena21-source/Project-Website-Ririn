# Tech Stack

Pure static site. No build system, no framework, no dependencies.

- HTML5 only
- No CSS file (inline/none currently)
- No JavaScript
- No package manager

## Commands

No build step. Open `index.html` directly in browser or serve with any static file server.

```bash
# quick local serve (if Python available)
python -m http.server 8080
```

## Conventions

- Single `index.html` — all content in one file
- One CSS file: `css/style.css` — all custom styles here, no inline `<style>` blocks in HTML
- Images referenced by filename only (flat structure, same dir as HTML)
- Tailwind V4 loaded via CDN script: `https://unpkg.com/@tailwindcss/browser@4`
- Custom theme tokens defined in `css/style.css` under `@theme {}` block
- Google Fonts loaded via `<link>` in `<head>`
