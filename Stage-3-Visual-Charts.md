# Stage 3 — Visual Charts & Posters

Stage 3 consumes a validated Stage 1 `FamilyTreeModel` and generates zero-dependency vector **SVG** posters alongside a companion self-contained **HTML** print wrapper (`@page` sizing + **Print / Save as PDF** button; pass `--no-html` to emit SVG only).

## Chart Types (`--type`)

| Type | Key Flag | Description |
| --- | --- | --- |
| `pedigree` *(default)* | `--root <id>` | Left-to-right orthogonal ancestor tree with Ahnentafel badges and generation headers. |
| `fan` | `--root <id>` | 180° radial ancestor fan poster with dynamic generation rings, paternal/maternal branch tints, wrapped 2-line labels, upright rotation, and center portrait with `--photos`. |
| `descendants` | `--root <id>` | Top-to-bottom union tree with non-overlapping sibling subtrees, flanking 2-partner layout, overhead union rails for 3+ partners, dotted divorced union lines, and footer legend. |
| `bowtie` | `--family <id>` or `--root <id>` | Couple-centered chart with Partner 1's ancestors fanning left, Partner 2's right, shared children below, dotted divorced lines, and footer legend. |

## Shared Engine & Styling

*Modules: `src/charts/layout.ts`, `theme.ts`, `pedigree.ts`, `fan.ts`, `descendants.ts`, `bowtie.ts`, `print-wrapper.ts`*

- **Themes (`--theme`):** `classic`, `modern`, `mono`
- **Page sizes (`--page`):** `a4`, `a3`, `a2`, `a1`, `auto`
- **Localization (`--lang`):** `en`, `da`
- **Portraits (`--photos`):** Automatically resolves `media.localFile ?? media.file` (preferring `_PRIM` photos) rendered inside circular `<clipPath>` frames. Pass `model.cached.json` after Stage 4 to embed local cached photos.
- **Cycle-safe traversal:** Handles pedigree collapse and avoids infinite loops.
- **Uniform card typography:** Word-wrapped 2-line SVG labels (`<tspan>`), symmetric lifespan formatting, and dashed union connectors (`.chart-link-divorced`).

## CLI Examples

```powershell
# Pedigree poster (A3, English, with portraits)
npm.cmd run stage3 -- --type pedigree --lang en --page a3 --photos

# Fan chart (Danish, modern theme)
npm.cmd run stage3 -- --type fan --lang da --theme modern --page a3 --photos

# Descendant chart
npm.cmd run stage3 -- --type descendants --root I1 --generations 4 --photos

# Bowtie chart for a specific couple family
npm.cmd run stage3 -- --type bowtie --family F1 --lang da --generations 4 --page a3 --photos
```

## Known Limitations

- **No direct PDF binary export:** Uses the companion `.html` print wrapper (`@page` CSS + browser **Print → Save as PDF**) to maintain zero runtime dependencies.
- **Wide descendant trees on paper:** Large multi-partner trees produce wide landscape SVGs best viewed digitally or printed on A2/A1/banner paper.
- **High-generation fan density (`7–8` generations):** Outer rings with 64–128 wedges can be narrow enough that long names truncate on line 2.
- **Deferred chart types:** Hourglass and Timeline/Lifespan charts are out of scope for Stage 3.
