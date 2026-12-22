# Stage 5 — Slide Decks & Branch Stories

Stage 5 transforms a validated Stage 1/4 `FamilyTreeModel` into zero-dependency, self-contained HTML5 **slide decks and branch stories** (`output/slides/`). Decks run directly from `file://` or HTTP with no build step, support keyboard/click/touch/hash navigation, include a slide overview grid, and print cleanly to landscape PDF (`@page { size: landscape; margin: 0; }`).

## Deck Modes (`--mode`)

| Mode | Key Flag | Slides Included |
| --- | --- | --- |
| `branch` *(default with `--root`)* | `--root <id>` | Title slide (portrait + badges), embedded Stage 3 chart (`fan` default), generation story slides with Ahnentafel badges, deduplicated photo gallery slide(s), sources bibliography, colophon |
| `couple` *(default with `--family`)* | `--family <id>` | Couple title slide with portraits & 7-state relationship badge, embedded Stage 3 `bowtie` chart, partner spotlight slides, shared timeline & children slide, family photo gallery slide(s), sources, colophon |
| `highlights` *(default without flags)* | — | Title slide, tree stats & top surnames, optional focal chart (`pedigree` default), top-scored notable story slides, curated photo highlights, sources, colophon |

## Interactive Viewer & Print-to-PDF

- **Keyboard shortcuts:** `ArrowRight` / `Space` / `PageDown` (next), `ArrowLeft` / `PageUp` (previous), `Home` / `End`, `O` or `G` (overview grid), `F` (fullscreen), `Escape` (close overview).
- **Toolbar & URL sync:** Previous/Next buttons, live slide counter, progress bar, Overview modal, Fullscreen button, Print/PDF button, touch swipe, and `#slide-N` hash synchronization.
- **Themes (`--theme`):** `classic`, `modern`, and `mono` (synchronized with Stage 3 `CHART_THEMES`).
- **Landscape PDF export:** `@page { size: landscape; margin: 0; }` and `@media print` expand each slide onto its own page with navigation chrome hidden and theme colors preserved.

## Shared Reuse, Media & Security

- Reuses `src/model-utils.ts`, `src/text.ts`, `src/i18n.ts`, `src/validator.ts`, Stage 2 `src/book/biography.ts`, Stage 3 `src/charts/` SVG renderers, and Stage 4 local media cache (`localFile ?? file`).
- Excludes MyHeritage `_CUTOUT Y` duplicates from photo gallery slides while keeping them usable for portrait slots.
- Enforces Stage 1 privacy parity (`full | redact | exclude`) and `http:` / `https:` URL sanitization.
- Escapes all HTML text, attributes, and embedded JSON (`</script>` neutralized as `\u003c/script>`).

## CLI Examples

```powershell
# Highlights overview deck (English, classic theme)
npm.cmd run stage5 -- --mode highlights --lang en --theme classic

# Branch story centered on an ancestor (Danish, modern theme, embedded fan chart)
npm.cmd run stage5 -- --mode branch --root I1 --generations 4 --lang da --theme modern

# Couple story from a family record (embedded bowtie chart)
npm.cmd run stage5 -- --mode couple --family F1 --lang en --theme mono
```

Key options: `--input <path>`, `--out <path>`, `--mode branch|couple|highlights`, `--root <id>`, `--family <id>`, `--generations <n>`, `--max-photos <n>`, `--max-stories <n>`, `--lang en|da`, `--theme classic|modern|mono`, `--chart pedigree|fan|descendants|bowtie`, `--title <text>`, `--no-photos`.

## Known Limitations

- **Browser Print-to-PDF:** PDF export uses the browser's Print dialog rather than a headless PDF binary dependency.
- **Free-text privacy:** Same structured-record privacy boundary as Stages 1–4 (`INDI`, `FAM`, `OBJE`).
