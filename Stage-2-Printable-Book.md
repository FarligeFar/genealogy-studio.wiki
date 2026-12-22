# Stage 2 — Printable Family Book

Stage 2 transforms `output/models/<privacy>/model.json` into a self-contained, print-ready HTML book (`output/books/book-<lang>.html`) designed for **Print → Save as PDF** in any modern browser, with zero runtime dependencies.

## Book Modes (`--mode`)

| Mode | Requires `--root`? | Description |
| --- | --- | --- |
| `all` *(default without `--root`)* | No | Entire tree grouped alphabetically by surname (`Living Individuals` and `Unknown Surname` placed last). |
| `ancestors` *(default with `--root`)* | Yes (`--root <id>`) | Ahnentafel-numbered ancestor chapters upward from a starting person. Dual `FAMC` branches get `#Na`/`#Nb` suffixes propagated to ancestors. |
| `descendants` | Yes (`--root <id>`) | Descending generation chapters downward from an ancestor. |

Every book also includes a **Cover** (page 1), **Table of Contents** (page 2), numbered **Sources & Bibliography**, an alphabetical **Name Index** with clickable anchor links, and a final **Colophon** page.

## Biography, Notes & Portraits

*Modules: `src/book/planner.ts`, `src/book/biography.ts`, `src/book/html.ts`*

- **Chronological life timeline** formatted as `Event title: date (age) - event details - location`, with undated events placed last.
- **Dynamic family relationship labels** based on `FAM` events (`Marriage`/`Ægteskab`, `Partners`/`Partnere`, `Divorced`/`Skilt`, `Engaged`/`Forlovet`, `Relationship (unknown status)`/`Forhold (ukendt status)`).
- **Rich date & custom event localization** across English (`en`) and Danish (`da`), including nested qualifiers (`FROM AFT ... TO ABT ...`), Danish custom `EVEN.TYPE` labels, and contact-only `RESI` mapping.
- **Deduplication & cleanup:** Collapses bilingual duplicate facts via `normalizePlaceKey()` while merging citations, and cleans vendor-exported HTML/CSS leftovers in `NOTE` fields via `cleanNoteText()`.
- **Portraits:** Selects primary portrait (`localFile ?? file`, preferring `_PRIM`). Passing Stage 4's `model.cached.json` embeds local cached photos automatically.
- **Print CSS:** Unified serif typography (`Georgia, "Times New Roman", serif`), `@page { size: A4; margin: 20mm 18mm 22mm 18mm; }`, `@bottom-center` running page numbers (suppressed on cover), lining numerals, and a screen-only **Print / Save as PDF** button hidden in `@media print`.

## CLI Options

| Flag | Default | Description |
| --- | --- | --- |
| `-i, --input <path>` | `output/models/redact/model.json` | Input Stage 1 model |
| `-o, --out <path>` | `output/books/book-<lang>.html` | Output HTML book path |
| `-m, --mode <mode>` | `ancestors` if `--root`, else `all` | `all`, `ancestors`, or `descendants` |
| `-l, --lang <en\|da>` | `en` | Output locale |
| `-r, --root <id>` | — | Starting individual ID (`ancestors` / `descendants`) |
| `-g, --generations <n>` | `12` | Maximum generations to include |
| `-t, --title <text>` | Auto-generated | Custom book title |

## Examples

```bash
npm run stage2
npm run stage2 -- --lang da --out output/books/book-da.html
npm run stage2 -- --mode ancestors --root I1 --generations 6 --lang da --out output/books/ancestors-da.html
npm run stage2 -- --mode descendants --root I1 --title "Family Descendants"
```

## Known Limitations

- **No computed inline page numbers:** Pure HTML + browser Print-to-PDF does not reliably support CSS `target-counter()`, so TOC and Name Index entries use clickable anchor links instead of page numbers while running page numbers appear in `@bottom-center`.
- **Verbatim source prose & typos:** Notes and place names are preserved verbatim and not machine-translated or spell-corrected.
- **Free-text privacy:** Privacy filtering applies to structured records, not free-text mentions inside deceased individuals' notes.
