# Localization & Testing

## Localization (`src/i18n.ts`)

Code, TypeScript interfaces, CLI flags, and documentation remain in **English**. All user-facing generated artifacts across Stages 2–5 use the shared, strongly-typed localization registry in `src/i18n.ts`:

- Supported locales via `--lang`: **`en`** (English, default) and **`da`** (Danish).
- Covers month names, date qualifiers, event and custom relationship labels, biography keywords, card headings, chapter titles, chart labels, and static site UI strings.
- **Adding a new language:** Add a single typed `LocaleStrings` entry in `src/i18n.ts`, register it in `LOCALES`, and allow the new code in `parseLocale()`.

## Automated Testing

Tests use Node.js's built-in test runner (`node --test`) and **synthetic fixtures only** (`test/fixtures/synthetic.ts`) — real family data from `data/` is never used or committed.

Suites follow **IEEE 829 specification headers** with `TS-...` / `TC-...` identifiers:

| Test File | Coverage |
| --- | --- |
| `test/encoding.test.ts` | Multi-encoding decoder (UTF-8/16, ANSI, ANSEL) |
| `test/parser.test.ts` | GEDCOM 5.5.1 parser |
| `test/dates.test.ts` | Structured date parser & range comparators |
| `test/normalizer.test.ts` | AST → `FamilyTreeModel` normalizer |
| `test/privacy.test.ts` | Privacy modes & media pruning |
| `test/quality.test.ts` | Quality analyzers & report rendering |
| `test/model-integrity.test.ts` | Referential & privacy invariants |
| `test/i18n.test.ts` | Localization registry (`en` / `da`) |
| `test/text.test.ts` | Text sanitization, URL decoding & escaping |
| `test/model-utils.test.ts` | Portrait, divorce/status, name & surname helpers |
| `test/book.test.ts` | Stage 2 book planner, biography & HTML renderer |
| `test/charts.test.ts` | Stage 3 SVG charts, bowtie, photos & print wrapper |
| `test/media-cache.test.ts` | Stage 4 local media cache & manifest (loopback mock HTTP) |
| `test/site.test.ts` | Stage 4 static site, XSS, i18n, media metadata & charts |
| `test/slides.test.ts` | Stage 5 slide decks (`branch`/`couple`/`highlights`), privacy, cutout & XSS |
| `test/quality-toolbox.test.ts` | Stage 6 data quality sniffers, localization, traceability, CSV/KPI UI & XSS |

### Current Test & Coverage Snapshot

- **92 / 92 tests passing** across **16 IEEE 829 suites**
- **94.99% lines** · **88.99% functions** · **77.94% branches**

### Run Tests & Coverage

```bash
npm test
node --test --experimental-test-coverage dist/test/*.test.js
```

## Project Conventions

- **Zero runtime dependencies** (TypeScript + Node.js built-ins only).
- **Stage isolation:** Shared helpers live in `src/`; stage-specific code lives in `src/<stage>/` (`book/`, `charts/`, `media/`, `site/`, `slides/`, and `quality/`).
- **Consistent output paths:** Stage 1 models in `output/models/<privacy>/`; downstream outputs in `output/books/`, `output/charts/`, `output/site/`, `output/media/`, `output/publish/`, `output/slides/`, and `output/quality/`.
- **Read-only source data:** Never modify or commit `data/*.ged` exports.
