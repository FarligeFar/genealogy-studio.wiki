# Getting Started

## Prerequisites

- **Node.js** (with ESM support and `--experimental-test-coverage`; `@types/node` targets `^22.0.0`)
- **npm** (`npm.cmd` on Windows PowerShell 5.1)
- A GEDCOM 5.5 / 5.5.1 / 7.0 (`.ged`) export file (plain text; `.gedz` ZIP archives are not unpacked automatically)

## Installation

Clone the repository and install dev dependencies (`typescript` and `@types/node` — there are **zero runtime dependencies**):

```bash
git clone https://github.com/FarligeFar/genealogy-studio.git
cd genealogy-studio
npm install
```

Place your raw `.ged` export inside `data/` (git-ignored except `.gitkeep` so private family data is never committed).

## Verify Setup

Run the TypeScript compiler and synthetic-fixture test suite:

```bash
npm test
```

## Available npm Scripts

| Script | Command | Purpose |
| --- | --- | --- |
| `npm run build` | `tsc` | Compile TypeScript into `dist/` |
| `npm test` | `tsc && node --test dist/test/*.test.js` | Run all IEEE 829 synthetic test suites |
| `npm run validate` | `tsc && node dist/src/validate.js` | Validate any `.ged` file across all 3 privacy modes |
| `npm run stage1` | `tsc && node dist/src/cli.js` | Parse `.ged` → `model.json` & `report.md` |
| `npm run stage2` | `tsc && node dist/src/book-cli.js` | Generate printable HTML family book |
| `npm run stage3` | `tsc && node dist/src/charts-cli.js` | Generate vector SVG charts & HTML print wrappers |
| `npm run stage4` | `tsc && node dist/src/site-cli.js` | Cache remote media & build interactive static website |
| `npm run stage5` | `tsc && node dist/src/slides-cli.js` | Generate HTML5 slide decks & branch stories |
| `npm run publish:site` | `tsc && node dist/src/publish-cli.js` | Package standalone deployable folder for a web host |

## Windows PowerShell Tips

- Use `npm.cmd` in Windows PowerShell 5.1 if execution policies restrict `npm.ps1`.
- When passing a `--title` containing `&` (for example `"Person A & Person B"`), run the compiled CLI directly with `node` after `npm run build` to avoid `cmd.exe` inserting `^` escape characters through `npm.cmd`:

```powershell
npm.cmd run build
node dist/src/site-cli.js --input output/models/redact/model.json --lang da --title "Person A & Person B"
```

## Output Directory Layout

All generated files live under `output/` (git-ignored):

```text
output/
├── models/     # Stage 1: <privacy>/model.json, report.md (Stage 4: model.cached.json)
├── books/      # Stage 2: printable HTML family books
├── charts/     # Stage 3: SVG charts & companion HTML print wrappers
├── site/       # Stage 4: interactive static website
├── media/      # Stage 4: local cached media & manifest.json
├── publish/    # Stage 4: standalone web-host deploy packages
├── slides/     # Stage 5: HTML5 slide decks & branch stories
└── quality/    # Stage 6: data quality toolbox reports (planned)
```
