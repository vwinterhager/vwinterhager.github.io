# CLAUDE.md

Guidance for Claude Code working in this repository.

## What this is

Vincent Winterhager's personal portfolio site — a single, self-contained **static HTML** site.
No build step, no JS framework, no external runtime dependencies. Fonts, images, and PDFs are
bundled locally under `assets/`.

- Repo: `vwinterhager/vwinterhager.github.io`
- Live at: `https://vwinterhager.de` (hosted on Railway)

## Structure

- `index.html` — the whole site (intro with animated canvas background, About, Publications,
  Teaching, Projects & Initiatives, CV, Contact). Dark/light theme toggle, default dark. There
  is a commented-out **Portfolio** card grid — search `PORTFOLIO (temporarily hidden` to re-enable.
- `imprint.html` / `privacy.html` — legal pages, linked from the footer.
  ⚠️ `imprint.html` has **no postal address** yet; a German Impressum legally requires a
  *ladungsfähige Anschrift*. Add before treating the site as compliant.
- `assets/` — `favicon.svg`, self-hosted Open Sans (`fonts/`), `profile.jpg`, `cv.pdf`,
  `dominance-indicators.pdf`, and `portfolio/` thumbnails.
- `cv_winterhager.tex` — LaTeX source behind `assets/cv.pdf` (not wired into the site).

## Editing rules

- It's one hand-written HTML/CSS file. Keep the existing style: inline `<style>` in `index.html`,
  CSS custom properties for theming (`:root` / `[data-theme="dark"]`), no framework, no bundler.
- Do **not** add absolute `https://vwinterhager.de` URLs unless deliberately setting
  canonical/OG tags — links are currently all relative, which keeps the site portable.
- No analytics/cookies/tracking — `privacy.html` states this. If that changes, update it.

## Run locally

```bash
python3 -m http.server 8003 --bind 127.0.0.1   # then open http://localhost:8003
```
(Config in `.claude/launch.json`.)

## Deployment (Railway)

Static site served by **Caddy** on Railway; config in `Caddyfile` + `nixpacks.toml`.
- Push to `main` → Railway auto-deploys (if the GitHub repo is connected), or `railway up` from
  a local clone.
- `Caddyfile` serves the repo root on `$PORT` and 301-redirects `www.vwinterhager.de` → apex.
- Custom domains (`vwinterhager.de` apex ALIAS + `www` CNAME) are configured in the Railway
  service, with DNS at INWX.

## Do NOT

- Introduce a build toolchain, framework, or CMS without being asked — the whole point is that
  this stays a zero-dependency static site.
