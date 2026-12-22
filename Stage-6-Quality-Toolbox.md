# Stage 6 — Data Quality Toolbox

> **Status:** Complete · **CLI:** `npm run stage6` (`src/quality-cli.ts`) · **Outputs:** `output/quality/quality-report.{md,json,html}`

Stage 6 is the final stage of the Genealogy Studio pipeline. It performs strictly **read-only**, GED-agnostic quality auditing across a normalized `FamilyTreeModel` using zero runtime dependencies.

## Sniffer Modules (`src/quality/sniffers.ts`)

1. **Dirty Notes (`dirty-notes`)** — Embedded HTML tags, raw/numeric/double-encoded HTML entities, leaked inline CSS / `data-*` attributes, Unicode replacement characters (`U+FFFD`), and long unformatted lines (`>= 450` chars), with match-centered evidence snippets.
2. **Name & Tag Anomalies (`name-tag-anomalies`)** — Empty, placeholder, or numeric names; unbalanced parentheses/brackets/quotes; duplicate whitespace; stray punctuation; unusual `EVEN.TYPE` values; and vendor `_` custom tags (skipping redacted `"Living"` placeholders).
3. **Duplicate Facts (`duplicate-facts`)** — Duplicate individual and family events/attributes using `normalizePlaceKey()` for bilingual place aliases (`Danmark`/`DK`/`Denmark`, `København`/`Copenhagen`, `Sverige`/`Sweden`, `Norge`/`Norway`, `Tyskland`/`Germany`).
4. **Fuzzy Place Typos (`fuzzy-places`)** — Bounded pure-TS Levenshtein edit distance (`1 | 2`) inside suffix + first-character buckets, always flagging the rarer spelling with exact owner references.
5. **Free-Text Privacy Risk Review (`privacy-risk`)** — Flags emails, phone numbers, ID-like patterns, street addresses, recent years, and living relatives' full names inside deceased individuals' notes/descriptions for manual review (**never auto-redacts**).
6. **Completeness & Evidence Gaps (`completeness`)** — Disconnected family islands (graph BFS), unparseable raw dates, deceased individuals without vital dates or person-level sources (skipping redacted living records), and summary KPIs for unsourced events and families.
7. **Tree Consistency Checks (`consistency`)** — Standard genealogical consistency rules: `living_but_too_old`, `fact_before_birth`, `fact_after_death`, `family_event_after_spouse_death`, `divorce_before_marriage`, `overlapping_marriages`, `multiple_biological_families`, `ancestor_cycle`, `baptism_far_from_birth`, `multiple_birth_facts`, `multiple_death_facts`, `multiple_marriages_same_couple`, `siblings_too_close` (excluding Twin/Triplet markers), `siblings_same_first_name` (grouped per family + name with necronym annotation), `large_spouse_age_gap`, `married_name_as_maiden_name`, `prefix_in_given_name`, `suffix_in_given_name`, `inconsistent_name_casing`, `place_looks_like_date`, `tagged_in_photo_before_birth`, `orphaned_source`, `orphaned_note`, `orphaned_media`, `duplicate_media_url`, and advisory parent-age review thresholds.

Also integrates **Stage 1 baseline checks** (`analyzeTreeQuality()`) and **model integrity validation** (`validateModelIntegrity()`).

## Outputs (`src/quality/report.ts`)

- **`quality-report.md`** — Grouped by severity (`high | medium | low`) and category.
- **`quality-report.json`** — Machine-readable report with metadata, stats, completeness KPIs, counts, and traceable findings.
- **`quality-report.html`** — Self-contained interactive dashboard with:
  - Clickable **KPI filter buttons** (total, severity levels, record types, disconnected islands)
  - Live search, category pills, severity dropdown, and localized **check-code dropdown**
  - **CSV export**, print CSS, XSS escaping, and themes (`classic | modern | mono`)

## Full Localization (`en` / `da`)

- Strongly-typed `quality` bundle and `codeLabels` for all **69 check codes** in `src/i18n.ts`.
- `src/quality/localize.ts` localizes finding `detail`, `suggestion`, `evidence`, `refs`, and GEDCOM date tokens into Danish when `--lang da` is used.

## Traceability

Every non-orphan finding resolves owner names and IDs (`Name (ID) — Event Label`) across individuals, families, top-level notes, sources, media, and place variations.

## CLI Usage

```bash
# Default (English, classic theme, emits md + json + html into output/quality/)
npm run stage6

# Danish interactive HTML dashboard with modern theme and edit distance 2
npm run stage6 -- --lang da --theme modern --format html --fuzzy-distance 2

# High-severity review only in JSON format
npm run stage6 -- --min-severity high --format json --max-items 200
```

| Flag | Default | Description |
| --- | --- | --- |
| `-i, --input <path>` | `model.cached.json` or `redact/model.json` | Input `FamilyTreeModel` JSON path |
| `-o, --out-dir <dir>` | `output/quality` | Output directory |
| `-l, --lang <en\|da>` | `en` | Output language |
| `--theme <classic\|modern\|mono>` | `classic` | HTML dashboard theme |
| `--max-items <n>` | `500` | Max findings emitted per section / output |
| `--format <md\|json\|html\|all>` | `all` | Output format(s) to generate |
| `--min-severity <low\|medium\|high>` | `low` | Minimum severity threshold |
| `--fuzzy-distance <1\|2>` | `1` | Max Levenshtein distance for fuzzy place typos |

## Related Encoding Fix

Stage 6's `replacement_char` check uncovered multi-byte UTF-8 characters split across GEDCOM `CONC` line breaks. `rejoinSplitUtf8AcrossConc()` in `src/encoding.ts` restores split 2-, 3-, and 4-byte UTF-8 sequences before decoding, benefiting Stages 1–6.

## Testing

- **Suite:** `TS-STAGE6-QUALITY` (`test/quality-toolbox.test.ts`, 10 synthetic test cases) + `TC-ENC-05` (`test/encoding.test.ts`).
