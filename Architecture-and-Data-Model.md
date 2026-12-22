# Architecture & Data Model

## Repository Layout

```text
genealogy-studio/
├── data/                  # Raw .ged exports (git-ignored except .gitkeep)
├── docs/
│   ├── system.md          # Living system architecture reference
│   └── stages/            # Stage release notes (stage-1.md .. stage-5.md)
├── output/                # Generated artifacts grouped by stage (git-ignored)
├── src/
│   ├── types.ts           # FamilyTreeModel & GEDCOM AST interfaces
│   ├── i18n.ts            # Shared localization registry (--lang en|da)
│   ├── text.ts            # Text sanitization, URL decoding & HTML/XML escaping
│   ├── model-utils.ts     # Shared timestamp, display-name, surname, status & portrait helpers
│   ├── encoding.ts        # Encoding detector & decoder (UTF-8/16, ANSI, ANSEL)
│   ├── parser.ts          # GEDCOM 5.5.1 parser (BOM, CONT/CONC, @@, _ tags)
│   ├── dates.ts           # Structured GEDCOM date parser & range comparators
│   ├── normalizer.ts      # AST -> FamilyTreeModel normalizer
│   ├── privacy.ts         # Living-status heuristic & full/redact/exclude filter
│   ├── quality.ts         # Tree statistics & data quality analyzers
│   ├── report.ts          # Markdown report renderer
│   ├── validator.ts       # Reusable FamilyTreeModel integrity validator
│   ├── validate.ts        # CLI to validate any .ged file
│   ├── cli.ts             # Stage 1 CLI entry point
│   ├── book/              # Stage 2: planner.ts, biography.ts, html.ts
│   ├── book-cli.ts        # Stage 2 CLI entry point
│   ├── charts/            # Stage 3: layout.ts, theme.ts, pedigree.ts, fan.ts, descendants.ts, bowtie.ts, print-wrapper.ts
│   ├── charts-cli.ts      # Stage 3 CLI entry point
│   ├── media/             # Stage 4: cache.ts (atomic resumable media cache)
│   ├── site/              # Stage 4: data.ts, styles.ts, charts-client.ts, assets.ts, renderer.ts
│   ├── site-cli.ts        # Stage 4 CLI entry point
│   ├── publish-cli.ts     # Standalone WWW publish packager
│   ├── slides/            # Stage 5: planner.ts, styles.ts, renderer.ts
│   └── slides-cli.ts      # Stage 5 CLI entry point
└── test/
    ├── fixtures/
    │   └── synthetic.ts   # Synthetic GEDCOM fixtures (no private data)
    └── *.test.ts          # IEEE 829 test suites
```

## Core Data Flow

```text
data/*.ged
  │
  ▼  decodeGedcomBuffer()   [src/encoding.ts]
  ▼  parseGedcom()          [src/parser.ts]
GedcomNode[] (AST)
  │
  ▼  normalizeGedcom()      [src/normalizer.ts + src/dates.ts]
FamilyTreeModel (raw)
  │
  ▼  applyPrivacyFilter()   [src/privacy.ts]
output/models/<privacy>/model.json ──▶ Consumed by Stages 2–5
  │
  ▼  analyzeTreeQuality()   [src/quality.ts + src/report.ts]
output/models/<privacy>/report.md
```

## Normalized Data Model (`model.json`)

All downstream stages consume `FamilyTreeModel` defined in `src/types.ts`:

| Top-level key | Contents |
| --- | --- |
| `meta` | Export metadata: `source`, `sourceName`, `version`, `encoding`, `exportedAt`, `file`, `privacyMode`, `customFields` |
| `individuals` | Map of `id -> Individual`: `names[]` (`given`, `surname`, `marriedName`, `formerName`), `sex`, `birth`, `death`, `burial`, `events[]`, `attributes[]`, `familyIdsAsSpouse[]`, `familyIdsAsChild[]`, `mediaIds[]`, `noteIds[]`, `inlineNotes[]`, `sources[]`, `customFields`, `isLiving`, `livingReason` |
| `families` | Map of `id -> Family`: `husbandId?`, `wifeId?`, `childrenIds[]`, `events[]`, `mediaIds[]`, `noteIds[]`, `inlineNotes[]`, `sources[]`, `customFields` |
| `sources` | Map of `id -> Source`: `title`, `author`, `publication`, `repository`, `text`, `mediaIds[]`, `noteIds[]`, `inlineNotes[]`, `customFields` |
| `media` | Map of `id -> MediaObject`: top-level `0 @O...@ OBJE` and inline `1 OBJE` records, plus vendor tags (`_PRIM`, `_ALBUM`, `_PHOTO_RIN`, `_FILESIZE`, `_POSITION`, `_DATE`, `_PLACE`) and optional `localFile` (populated by Stage 4) |
| `notes` | Map of `id -> NoteRecord`: top-level `0 @N...@ NOTE` records |

## Shared Helpers Reused Across Stages

| Module | Purpose |
| --- | --- |
| `src/model-utils.ts` | `formatLocalTimestamp`, `getDisplayName`, `getEffectiveSurname`, `resolveFamilyRelationshipStatus` (7-state classification), `isFamilyDivorced`, `getPrimaryPortrait` |
| `src/text.ts` | `cleanNoteText`, `decodeFormUrl`, `normalizePlaceKey`, `escapeHtml`, `escapeXml` |
| `src/i18n.ts` | Strongly-typed `LocaleStrings` registry (`en`, `da`), `parseLocale`, `getLocale` |
| `src/validator.ts` | `validateModelIntegrity()` checking keys, cross-references, and privacy invariants |

## Media Handling Across Stages

GEDCOM `OBJE` records often store signed remote CDN URLs (e.g., expiring query timestamps like `e=<unix_ts>`).

- **Stage 1:** Records `file` verbatim with zero network calls and prunes living-only media in `redact` / `exclude` modes.
- **Stage 2 (Book) & Stage 3 (Charts):** Serve `media.localFile ?? media.file`. Before Stage 4 runs, remote URLs are used directly; once Stage 4 populates `localFile` (in `model.cached.json` or via `--write-model`), Stages 2 and 3 automatically use local cached images.
- **Stage 4 (Website):** Downloads reachable `http(s)://` media into `output/media/`, writes `localFile` paths, and handles expired/unreachable URLs gracefully with warnings and fallback placeholders.
