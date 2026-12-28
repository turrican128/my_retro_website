# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**my_retro_website** — A static retro 80s synthwave-themed personal website for Alex Goldblat (8bitretro.tech), written in Hebrew (RTL). No build step, no backend, no framework — just HTML files with embedded TailwindCSS CDN and inline styles.

## Deployment

- Hosted on **GitHub Pages** from the `docs/` directory with a custom domain (`CNAME` → `8bitretro.tech`).
- To deploy: push to `main`. Changes to files in `docs/` go live automatically.

## Architecture

All pages live in `docs/`. There is no templating engine — navigation, `<head>`, and animations are **duplicated across every HTML file**. When making changes that affect shared structure (nav, background, fonts, scanline overlay), update each file individually.

**Key pattern across all pages:**
- `<html lang="he" dir="rtl">` — Hebrew, right-to-left
- TailwindCSS loaded via CDN (`https://cdn.tailwindcss.com`) — no local build
- "Press Start 2P" pixel font from Google Fonts
- Animations (`neonGradient`, `scanline-overlay`, `outrunPan`) defined in per-page `<style>` blocks
- All layout uses Tailwind utility classes directly in HTML; `src/style.css` and `src/scripts.js` are effectively empty

**Color palette (neon synthwave):**
- Cyan: `#00fff3` / Tailwind `cyan-300/400`
- Magenta: `#ff2dd2` / Tailwind `pink-300/400`
- Background: `bg-gradient-to-b from-purple-900 via-pink-700 to-black`

## Content

All site text is in **Hebrew** and lives in `content/site_content.md`. This is a reference/source file — it is not consumed programmatically; HTML pages are written separately.

## Pages

| File | Hebrew title | Purpose |
|------|-------------|---------|
| `docs/index.html` | דף הבית | Home: hero bio, OutRun animation, 3-card grid |
| `docs/about.html` | עליי | Personal profile + image gallery |
| `docs/projects.html` | פרויקטים | Portfolio showcase with CRT-frame styling |
| `docs/contacts.html` | צור קשר | Contact form + social links |
| `docs/releases.html` | ריליסים | C64 demo/software releases with CSDb links |
| `docs/rambo.html` | רמבו: הסיפור של הקראק | The story of the Rambo +2HDG crack (CSDb 266922), reached from the wide card on Home and from Releases (not in the nav). Hand-written page with an English mirror in `docs/en/`; pictures in `docs/assets/images/rambo/`, all captured from the released disk |
| `docs/tools.html` | כלים | Open-source tools I released (txt2dirart, tap2pdf, c64lint, dirarttool), with GitHub download links. One `<article>` per tool, add new ones as siblings |
| `docs/devlog.html` | יומן פיתוח | Fist II Remaster devlog, reached from a card on Projects (not in the nav). **Generated, don't hand-edit the devlog pages:** source is `devlog/posts.json` + `devlog/posts/<slug>.<lang>.html`; run `python devlog/build.py` (or use the editor: `python devlog/editor.py` on :5120, see `devlog/README.md`). Pages are flat `docs/devlog-<slug>.html` + `docs/en/...` so the shared JS asset paths resolve. Images in `docs/assets/images/devlog/`; never publish ripped third-party assets from the game repo (see its .gitignore). Beta downloads (`{download:file|version}` cards): source files in `devlog/downloads/` (tracked, not served); `build.py` copies to `docs/downloads/fist2/` only what a published post links and deletes the rest. **Never publish a game build named with `tr`, `heli` or `preview` as a separate word** (e.g. `fist2-tr.prg`, `*-preview-packed.prg`): they contain ripped Target Renegade / Heli Rescue assets; the editor and `build.py` refuse them. "Support the development" links (Ko-fi / Buy Me a Coffee / PayPal.me) live in `devlog/posts.json` → `support` (edited in the editor's כותרת היומן view); **nothing shows until a link is set** (then: a card on both index pages + a slim line at the end of every post) |

## Conventions

- No build commands. Open HTML files directly in a browser or push to GitHub Pages.
- To preview locally: `python app.py` (or double-click `launch.bat`) serves `docs/` on
  http://127.0.0.1:8000 and opens a browser tab. `--page tools` opens a specific page,
  `--port` changes the port, `--no-browser` skips opening the tab. Standard library only,
  and it sends no-cache headers so a refresh always shows your latest edit.
- Prefer editing existing files over creating new ones.
- New pages must replicate the nav/head/animation boilerplate from an existing page.
- Images go in `docs/assets/images/`. Reference them as relative paths (`assets/images/filename.jpg`).
- Do not introduce JavaScript frameworks or npm tooling — keep it dependency-free.
- Branch strategy: feature branches prefixed with `claude/` for AI-assisted work.
