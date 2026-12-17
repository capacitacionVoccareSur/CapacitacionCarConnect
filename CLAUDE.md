# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Static single-page HTML portal for **Carconnect** — an internal training and operations reference for cabin agents of a satellite vehicle tracking company based in Ecuador. The site covers service protocols: vehicle blocking/unblocking, theft emergencies, GPS platform usage, and roadside assistance (Addiuva program).

Remote: `https://github.com/capacitacionVoccareSur/CapacitacionCarConnect.git`

## Development

No build tools, no package manager, no dependencies to install. To preview the site, open `index.html` directly in a browser or use any static file server:

```bash
# Python (if available)
python -m http.server 8080

# Or just open the file directly
start index.html
```

To deploy, commit and push to `main` — the repo is served as a static site from GitHub.

There are no tests, linters, CI/CD pipelines, or pre-commit hooks.

## Architecture

Everything lives in a single `index.html` file:

- **CSS** — all styles are in a `<style>` block in `<head>`. Uses CSS custom properties defined in `:root`: fonts (`--f-display` Source Serif 4 for headings and the agent script, `--f-body`/`--f-head` Libre Franklin for text, labels and controls, `--f-mono` system monospace), the "teal on paper" palette (`--bg`, `--paper`, `--surface`, teal `--ink` for headings/links/active states, `--text*` for body), semantic alert colors only for warnings (`--red*`, `--amber*`, `--green*`, each with `-lite` and `-line`), and shared values (`--maxw`, `--r`). The header is dark charcoal (#17191B) with white bold title; headings are bold (700). The logo lime is not used elsewhere in the UI. Style rules: sentence case everywhere (no uppercase tracked labels), no numbered chips or colored side stripes, no violet, one button style (`.pbtn`, `.pbtn.primary`), one radius (`--r`), no shadows. Use the variables instead of hard-coded fonts or colors.
- **HTML content** — structured as named `<section>` tabs: `#saludo`, `#bloqueo`, `#plataforma`, `#addiuva`, `#robo`, `#documentos`. The financieras reply template (`copyPlantilla()`) lives in the last card of `#bloqueo` (there is no separate Plantilla tab). Write Spanish text with correct accents. Every clickable element needs a visible hover and press state (see the "Hover y pulsación" CSS block).
- **JS** — all inline in a `<script>` at the bottom. Three IIFEs handle: sticky nav highlighting (IntersectionObserver), back-to-top button, and the platform screenshot carousel (`car-plat`). One named function `copyPlantilla()` handles clipboard copy for the service template.
- **Analytics** — Google Analytics `G-98LCT43ENK` loaded in `<head>`.

### Asset structure

```
img/
  carconnect logo.jpg     # Header logo
  cap-01.png – cap-08.png # GPS platform screenshots (used in carousel)
  cap-soa.png             # SOA section screenshot
  "PROVY Y PROVINCIA .png"

*.pdf                     # Protocol and training PDFs embedded via <iframe> in the page
```

### UI component patterns

Reusable CSS classes used throughout the content:

| Class | Purpose |
|---|---|
| `.speech-block` | Styled "agent script" blocks with pulsing cyan dot |
| `.fase` / `.fase-big` | Numbered phase cards for step-by-step procedures |
| `.steps` / `.st` | Vertical numbered step list with connecting line |
| `.nota.warn/stop/go/info` | Callout boxes (amber/red/green/cyan) |
| `.esc-grid` / `.esc` | Scenario comparison cards |
| `.flow` / `.fnode` | Flowchart nodes (start, decision, action-g/r/b/a/v, end) |
| `.acc` (`<details>`) | Accordion sections |
| `.carousel` / `.car-track` | Image carousel: native scroll-snap (touch/trackpad swipe), mouse drag, arrow keys, thumbnails (`#<id>-thumbs`); `carMove()` / `carGoTo()`. The lightbox (`openLb`) can step through carousel photos (←/→, swipe) |
| `.pdf-viewer` | PDF embed with toolbar (download/open buttons + `<iframe>`) |
| `.tag.stop/go/neu` | Inline status badges |
| `.brand-card` | Insurance/service provider cards |
| `.lb` | Lightbox overlay for image zoom |
| `.subtabs` / `.subpanel` | Sub-tabs inside a section (`subTab(btn, panelId)`), used to keep each view within one screen |

Layout goal: each tab / sub-tab should fit in the viewport without scrolling (checked at 1366×768) unless unavoidable. Exception chosen by the user: **Bloqueo** and **Plataforma** scroll, with each `.fase` shown as a separate card (scoped CSS `:is(#bloqueo,#plataforma) .fase`) — don't add sub-tabs there. Protocolo robo uses sub-tabs.
