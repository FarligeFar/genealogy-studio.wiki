# Stage 1 — Core Parser, Model, Privacy & Quality Report

Stage 1 establishes the TypeScript (Node.js ESM) foundation and produces `output/models/<privacy>/model.json` and `output/models/<privacy>/report.md` from a GEDCOM 5.5 / 5.5.1 / 7.0 (`.ged`) export (plain text; `.gedz` archives, `SCHMA` definitions, and `FAMC.PEDI` are not unpacked explicitly).

## Capabilities

### Encoding Decoder & GEDCOM 5.5.1 Parser
*Modules: `src/encoding.ts`, `src/parser.ts`*

- Detects and decodes **UTF-8** (with/without BOM), **UTF-16 LE/BE**, **Windows-1252 / ANSI**, **ISO-8859-1**, **Macintosh**, **ASCII**, and legacy GEDCOM **ANSEL** (including combining diacritics) via BOM and `1 CHAR` header inspection.
- Strips UTF-8 BOM (`\uFEFF`) and handles `\r\n`, `\n`, and `\r` line endings.
- Resolves `CONT` (newline continuation) and `CONC` (direct concatenation) at any nesting level.
- Unescapes literal `@@` to `@` while preserving `@XREF@` pointers.
- Preserves vendor custom `_` tags across all record levels.

### Structured Date Parser
*Module: `src/dates.ts`*

- Exact dates (`DD MMM YYYY`, `MMM YYYY`, `YYYY`) and dual-year notation (`1723/24`).
- Qualifiers and ranges: `ABT`, `CAL`, `EST`, `BEF`, `AFT`, `BET ... AND ...`, `FROM ... TO ...`, `FROM`, `TO`, `INT ... (...)`, and `(phrase)`.
- Calendar escapes: `@#DGREGORIAN@`, `@#DJULIAN@`, `@#DHEBREW@`, `@#DFRENCH R@`.
- Range-aware comparison (`isDateStrictlyBefore`) so partial dates do not trigger false-positive ordering errors.

### Normalizer & Privacy Filter
*Modules: `src/normalizer.ts`, `src/privacy.ts`*

- Normalizes `HEAD`, `INDI`, `FAM`, `SOUR`, and both top-level and inline `OBJE` / `NOTE` records.
- Extracts vendor name/media tags (`_MARNM`, `_FORMERNAME`, `_PRIM`, `_ALBUM`, `_PHOTO_RIN`, `_FILESIZE`, `_POSITION`, `_DATE`, `_PLACE`, `_UPD`, `_UID`).
- Applies `full`, `redact`, or `exclude` privacy filtering (see [[Privacy & Security|Privacy-and-Security]]).

### Data Quality Report
*Modules: `src/quality.ts`, `src/report.ts`*

Generates `report.md` with tree statistics (counts, sex breakdown, date span, top 10 surnames and places) and four analyzers:

1. **Unlinked individuals** — No `FAMC` / `FAMS` or family references.
2. **Impossible / suspicious dates** — `death_before_birth`, `burial_before_birth`, `burial_before_death`, `unrealistic_lifespan` (> 115 years), `future_date`, `child_before_parent_birth`, `parent_too_young` (< 12), `parent_too_old` (> 65 mother / > 85 father), `child_after_parent_death`, `marriage_before_birth`, `marriage_after_death`, `marriage_too_young` (< 12).
3. **Potential duplicates** — Individuals sharing the same normalized name and birth year (excluding `"Living"`).
4. **Place name variations** — Distinct place strings sharing the same normalized key, including bilingual aliases (`Denmark`/`Danmark`/`DK`, `Copenhagen`/`København`, `Sweden`/`Sverige`, `Norway`/`Norge`, `Germany`/`Tyskland`).

Sections default to the top 50 entries; pass `--full-report` to emit all items.

### Model Integrity & GEDCOM Validator
*Modules: `src/validator.ts`, `src/validate.ts`*

- `validateModelIntegrity()` verifies map key/ID consistency, referential integrity (`FAMC`/`FAMS`, `HUSB`/`WIFE`/`CHIL`, `mediaIds`, `noteIds`, `sources`), and privacy invariants across all three modes.
- `npm run validate -- <path.ged>` confirms any `.ged` file parses (`HEAD`/`TRLR`), normalizes, and passes integrity checks.

## CLI Usage

```bash
# Validate a GEDCOM file across full, redact, and exclude modes
npm run validate -- data/family.ged

# Default Stage 1 run (redact mode)
npm run stage1 -- --input data/family.ged

# Full options
node dist/src/cli.js \
  --input data/family.ged \
  --out-dir output/models/full \
  --privacy full \
  --max-age 110 \
  --full-report
```
