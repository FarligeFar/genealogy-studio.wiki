# Stage 5 — Slide Decks & Branch Stories

Stage 5 transforms a validated Stage 1/4 `FamilyTreeModel` into zero-dependency, self-contained HTML5 **slide decks and branch stories** (`output/slides/`). Decks run directly from `file://` or HTTP with no build step, support keyboard/click/touch/hash navigation, include a slide overview grid and fullscreen mode, and print cleanly to landscape PDF (`@page { size: landscape; margin: 0; }`).

## Deck Modes (`--mode`)

| Mode | Key Flag | Slides Included |
| --- | --- | --- |
| `branch` *(default with `--root`)* | `--root <id>` | Title slide (portrait + badges), embedded Stage 3 chart (`fan` default, poster header stripped), generation story slides (*Focus Person*, *Parents*, *Grandparents*, *Great-Grandparents*, *N× Great-Grandparents*) with Ahnentafel badges & clamped `2×2` cards, deduplicated photo gallery with relationship chips, optional sources, colophon |
| `couple` *(default with `--family`)* | `--family <id>` | Couple title slide with portraits & 7-state relationship badge, embedded Stage 3 `bowtie` chart (header stripped), **combined couple slide** (both partners side-by-side above the **enriched shared timeline** & children), family photo gallery with relationship chips, optional sources, colophon |
| `highlights` *(default without flags)* | — | Title slide, tree stats & top surnames, optional focal chart (`pedigree` default, header stripped), top-scored notable story slides with **top-right Family Score badge & legend**, curated photo highlights, optional sources, colophon |

## Highlights & Refinements

- **Enriched Shared Couple Timeline (`couple` mode):** Chronologically merges direct `FAM` events (`MARR`, `ENGA`, `MARC`, `DIV`, custom `EVEN`), shared residences/censuses (`RESI`/`CENS`, same year + normalized place), shared moves/emigrations (`EMIG`/`IMMI`/`MOVE`), children's births, applicable **Silver (25 yr) / Golden (50 yr) wedding anniversaries**, and partner deaths.
- **Family Score Gamification (`highlights` mode):** Every featured story slide displays a top-right **`Family Score: N`** / **`Familiescore: N`** badge plus a compact legend:
  - Birth date `+2` · Death date `+2` *(deceased without date = `0`)* · Unique children `+1` each · Events `+1` (max `5`) · Facts/attributes `+1` (max `3`) · Notes `+3` each · Photo `+4` (redacted living excluded).
- **Canonical Photo Deduplication & Relationship Tags:** Merges MyHeritage inline `OBJE` clones sharing `_PHOTO_RIN` / `localFile` / `file` so all tagged people appear as chips (focal relationships sorted first), while hiding `_CUTOUT Y` duplicates in gallery slides and keeping them available for portraits.
- **Clean Typography & Chart Framing:** Embedded Stage 3 SVGs strip duplicate `.chart-title`/`.chart-subtitle`/top-divider headers and crop `78px` from `viewBox` so charts render larger; compact cards clamp long facts cleanly with ellipsis; empty sources slides are omitted automatically.

## Interactive Viewer & Print-to-PDF

- **Keyboard shortcuts:** `ArrowRight` / `Space` / `PageDown` (next), `ArrowLeft` / `PageUp` (previous), `Home` / `End`, `O` or `G` (overview grid), `F` (fullscreen), `Escape` (close overview).
- **Toolbar & URL sync:** Previous/Next buttons, live slide counter, progress bar, Overview modal, Fullscreen button, Print/PDF button, touch swipe, and `#slide-N` hash synchronization.
- **Themes (`--theme`):** `classic`, `modern`, and `mono` (synchronized with Stage 3 `CHART_THEMES`).
- **Landscape PDF export:** `@page { size: landscape; margin: 0; }` and `@media print` expand each slide onto its own page with navigation chrome hidden and theme colors preserved.

## Shared Reuse, Media & Security

- Reuses `src/model-utils.ts`, `src/text.ts`, `src/i18n.ts`, `src/validator.ts`, Stage 2 `src/book/biography.ts`, Stage 3 `src/charts/` SVG renderers, and Stage 4 `buildMediaOwnerIndex()` + local media cache (`localFile ?? file`).
- Enforces Stage 1 privacy parity (`full | redact | exclude`), `http:` / `https:` URL sanitization, and escaped HTML/JSON (`</script>` neutralized as `\u003c/script>`).

## CLI Examples

```powershell
# Highlights overview deck (English, classic theme)
npm.cmd run stage5 -- --mode highlights --lang en --theme classic

# Branch story centered on an ancestor (Danish, modern theme, embedded fan chart)
npm.cmd run stage5 -- --mode branch --root I1 --generations 4 --lang da --theme modern

# Couple story from a family record (embedded bowtie chart + combined partner/timeline slide)
npm.cmd run stage5 -- --mode couple --family F1 --lang en --theme mono
```

Key options: `--input <path>`, `--out <path>`, `--mode branch|couple|highlights`, `--root <id>`, `--family <id>`, `--generations <n>`, `--max-photos <n>`, `--max-stories <n>`, `--lang en|da`, `--theme classic|modern|mono`, `--chart pedigree|fan|descendants|bowtie`, `--title <text>`, `--no-photos`.

## Known Limitations

- **Browser Print-to-PDF:** PDF export uses the browser's Print dialog rather than a headless PDF binary dependency.
- **Free-text privacy:** Same structured-record privacy boundary as Stages 1–4 (`INDI`, `FAM`, `OBJE`).
