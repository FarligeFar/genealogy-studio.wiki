# Stage 4 — Interactive Website & Local Media Cache

Stage 4 adds a resumable, interrupt-safe **local media cache** (`output/media/`) and a self-contained, zero-dependency **interactive static family website** (`output/site/`) localized in `en` and `da`.

## Local Media Cache (`src/media/cache.ts`)

- Downloads reachable `http(s)://` media URLs into `output/media/` (git-ignored) and populates `localFile` on each `MediaObject`.
- Deterministic single-hyphen filenames: `<personId>-<mediaId><ext>`, `<familyId|sourceId>-<mediaId><ext>`, `SHARED-<mediaId><ext>`, or `UNLINKED-<mediaId><ext>` (shared media downloaded once).
- Supports **images** (`.jpg`, `.png`, `.webp`, `.gif`, `.svg`, `.bmp`, `.avif`, `.tif`, `.heic`), **video** (`.mp4`, `.webm`, `.mov`, `.avi`, `.mkv`, `.ogv`, `.m4v`), **audio** (`.mp3`, `.wav`, `.m4a`, `.ogg`, `.flac`, `.aac`, `.wma`), **documents/archives** (`.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`, `.odt`, `.rtf`, `.txt`, `.csv`, `.html`, `.xml`, `.json`, `.zip`, `.rar`, `.7z`, `.tar`, `.gz`), and falls back safely to `.bin` for unknown MIME types.
- **Atomic & resumable:** Downloads to `<file>.part` and renames on HTTP 2xx with `AbortSignal` / `SIGINT` cleanup and a `output/media/manifest.json` index.
- Skips already-cached files and previously failed/expired URLs (override with `--force-media` / `--retry-failed`).
- Non-destructive by default: writes updated `localFile` paths to `<inputDir>/model.cached.json` (pass `--write-model` to update in place or `--model-out <path>` for a custom path).

## Interactive Static Website (`src/site/`)

Emits `index.html`, `styles.css`, `data.js` (`</script>`-escaped), `charts.js`, `app.js`, standalone `charts/*.svg`, and optional `--copy-media` portability into `output/site/media/`. Works over both `file://` and HTTP hosting.

| Route | Features |
| --- | --- |
| `#/` | Overview with search bar, clickable stat cards, year span, and surname chips |
| `#/people` | Full-text search with name-first ranking, **Name only** toggle, living/sex/surname/has-photo filters, locale-aware sorting |
| `#/person/<id>` | Portrait avatar, **Show in chart** button, mini-pedigree, timeline, notes, sanitized `http`/`https` links, citations, and deduplicated photos (MyHeritage `_CUTOUT Y` duplicates hidden while kept for avatars) |
| `#/families` & `#/family/<id>` | 7-state relationship badges (married, divorced, separated, engaged, partners, contract, unknown), singular/plural child counts, events, notes, and family media |
| `#/sources` | Searchable bibliography with backlinks to referencing people and families |
| `#/media` | Lightbox gallery with multi-person inverted tags, album/person/status filters, **Show profile cutouts** toggle (off by default), cache summary, and native viewers for images, PDFs, video, audio, and documents |
| `#/charts` & `#/charts/<type>/<id>` | Dynamic live SVG charts (`pedigree`, `fan`, `descendants`, `bowtie`) centered on any person, depth `2–8`, circular portraits, pan/zoom, click-to-profile, double-click to re-center, **Download SVG**, **Print / PDF**, and per-mother column alignment for multi-partner descendants |

Themes (`--theme`): `classic`, `modern`, `mono` (matching Stage 3).

## WWW Publish Packager (`npm run publish:site`)

`src/publish-cli.ts` builds a completely standalone deployment package in `output/publish/<name>/` ready to upload directly to a web host root:

- Always enables `copyMedia: true` with zero `../` escaping paths.
- Runs an automated portability check (`escapingRefs`, `remoteUnCachedRefs`).
- Reports total file count and size, and prints a privacy warning when `privacyMode === 'full'`.
- Uses already-cached media offline by default (pass `--download-media` to fetch missing remote files first).

## CLI Examples

```powershell
# Build English interactive website with media cache and Stage 3 charts
npm.cmd run stage4 -- --root I1 --lang en --theme classic

# Scoped media download for one person + ancestors (3 generations), Danish site
npm.cmd run stage4 -- --person I1 --scope ancestors --generations 3 --include-family-media --lang da

# Offline rebuild reusing cached media and copying into output/site/media/
npm.cmd run stage4 -- --skip-media --copy-media --root I1 --lang en

# Build a standalone WWW publish package
npm.cmd run publish:site -- --input output/models/redact/model.json --out output/publish/family-site --root I1 --lang da
```

Key options: `--input`, `--out`, `--media-dir`, `--root`, `--chart-roots`, `--family`, `--generations`, `--lang`, `--theme`, `--title`, `--no-charts`, `--no-photos`, `--person`, `--scope all|person|ancestors|descendants`, `--include-family-media`, `--skip-media`, `--force-media`, `--retry-failed`, `--copy-media`, `--write-model`, `--model-out`, `--concurrency`, `--timeout-ms`, `--max-mb`, `--limit`.

## Known Limitations

- **Separate server/client chart engines:** Stage 3 SVG posters and Stage 4 live browser charts maintain separate layout code to avoid a browser bundler or runtime dependencies.
- **Free-text notes & shared media privacy:** Same structured-record privacy boundary as Stages 1–3.
- **No parish/place map view yet:** Places are searchable in `#/people` and shown in timelines/media; a dedicated Places index/map is deferred.
