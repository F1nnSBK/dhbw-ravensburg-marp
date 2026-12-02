---
name: dhbw-presentation
description: Create, edit, style, debug, and export DHBW Ravensburg Marp presentations (slides.md) including scientific SVG plots, architecture diagrams, and PDF/PPTX/HTML builds. Enforces git branch isolation, corporate design tokens, strict 16:9 safe-area bounds, and high data-ink ratio visualizations.
---

# DHBW Ravensburg Marp Presentation

Instructions for building, styling, and exporting academic and technical presentations for DHBW Ravensburg with Marp.

## Output Hygiene (Prevent Instruction Leakage)

- Treat every rule and term in this document as **internal layout/rendering logic**, never as slide text.
- NEVER write meta-terminology from these instructions (such as "Data-Ink Ratio", "Corporate Design", "KPI Card", "Safe Zone", "Marp", or CSS variable names) into slide titles, subtitles, bullets, captions, or speaker notes unless the talk itself is explicitly about visualization theory.
- Maintain a clean academic register: do not place decorative emojis in slide headings, cards, or bullet lists.

## Git Branching Protocol

1. **Verify branch first:** Always run `git branch --show-current` before editing `slides.md` or assets.
2. **Keep `main` untouched:** `main` is the clean template branch. NEVER edit or commit presentation content on `main`.
3. **Create topic branches via npm:** If currently on `main` or starting a new presentation, initialize a branch first:
   ```bash
   npm run new <topic-slug>
   # Example: npm run new t2000-praxisarbeit
   ```
4. **Isolate commits:** Commit all slide and asset changes exclusively to the active presentation branch.

## Corporate Design & Viewport Constraints

### Color Tokens
Use CSS custom properties (`var(--dhbw-...)`) in slide HTML/CSS, and raw hex codes inside inline `<svg>` attributes for reliable PDF/PPTX export:
- `--dhbw-red`: `#E2001A` — primary brand accent, bullets, focal data series, key metrics (use selectively for emphasis)
- `--dhbw-dark-red`: `#8E130A` — secondary accent, code highlights
- `--dhbw-slate`: `#5C6971` — headers, subtitles, chart axes, chapter backgrounds
- `--dhbw-dark`: `#22252A` — primary text, slide titles, direct plot annotations
- `--dhbw-light`: `#F8F9FA` — card backgrounds, subtle surface highlights
- `--dhbw-light-border`: `#E2E6E9` — dividers, card borders, subtle reference lines

### Strict 16:9 Safe Area (Zero Overflow)
- **Slide canvas:** `1280px` × `720px` (16:9).
- **Vertical content budget:** Maximum **572px** usable height (reserved `top: 86px` header and `bottom: 62px` footer).
- **Mandatory two-column split:** Whenever a slide combines metric/KPI cards with a plot or diagram, ALWAYS place them side by side inside `<div class="columns">`—never stack them vertically.
- **Bounded SVG height:** Every inline `<svg>` MUST declare a `viewBox` and constrain rendered height (e.g., `style="max-height: 420px; width: 100%; height: auto;"`) so plots never bleed into the `62px` footer margin.

## Scientific Visualization Rules (Maximize Data-Ink Ratio)

1. **Vector-only graphics:** Always render plots, charts, and system architectures as clean, responsive inline `<svg>`. Never use raster formats (PNG, JPEG, WebP) for diagrams or data plots.
2. **Maximize Data-Ink Ratio:** Every visible stroke must represent data or essential structural context.
   - Eliminate chartjunk: no outer chart frames, tinted plot backgrounds, drop shadows, 3D effects, or dense gridlines.
   - Keep axes minimal: thin `#5C6971` axis lines; add `#E2E6E9` reference lines only when exact threshold reading is necessary.
   - Prefer direct series and value labels placed next to lines/bars over detached legend boxes where space allows.
3. **Plain SVG typography (no LaTeX):** SVG `<text>` nodes do not compile LaTeX. Never write `\textbf`, `\frac`, or `$...$` inside `<svg>` markup or chat snippets meant for SVG labels. Use Unicode math characters (`Δ`, `σ`, `μ`, `≤`, `×`, `±`), `<tspan>` offsets for sub-/superscripts, and standard `font-weight` attributes.
4. **Plot color hierarchy:**
   - `#E2001A` — primary data series or highlighted finding
   - `#5C6971` — axes, tick labels, secondary comparison series
   - `#9AA5AC` — baselines, confidence bounds, reference methods
   - `#22252A` — direct value callouts

## Build & Verification Commands

```bash
# Live development server (Port 8080, auto-reload)
npm start

# Export all formats (HTML, PDF, PPTX)
npm run build:all

# Single-format exports
npm run build:html  # -> dist/index.html
npm run build:pdf   # -> dist/slides.pdf
npm run build:pptx  # -> dist/slides.pptx
```

After adding or resizing layouts and SVGs, run `npm run build:pdf` (or check the live preview) to confirm zero vertical overflow across all edited slides.