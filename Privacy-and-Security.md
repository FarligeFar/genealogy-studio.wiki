# Privacy & Security

## Living-Status Evaluation

Every individual is classified as **living** or **deceased** by `evaluateLivingStatus()` and iterative family-based historical inference in `src/privacy.ts`:

1. Has a `DEAT`, `BURI`, or `CREM` event → **deceased**.
2. Has a known birth year with `referenceYear - birthYear > maxLivingAge` (default `110`) → **deceased**.
3. Lacks own birth/death dates, **but** is linked to a historical event, marriage, child born before `cutoff + 12`, spouse born before `cutoff - 25`, or parent born before `cutoff - 80` → **deceased** (prevents over-redacting 1600s–1800s ancestors).
4. Otherwise (recent birth or unknown birth without historical links) → **living** (conservative default).

## Privacy Modes (`--privacy`)

| Mode | Behavior |
| --- | --- |
| `full` | Keeps all records and annotates `isLiving` / `livingReason`. Recommended for private local use only. |
| `redact` *(default)* | Masks living individuals as `"Living"`, clears personal events, attributes, notes, sources, and media references, preserves family links (`FAMC`/`FAMS`), and prunes living-only `media` records. |
| `exclude` | Removes living individuals completely, strips their IDs from `families`, and prunes living-only `media` records. |

> **Important limitation:** Privacy filtering operates on structured records (`INDI`, `FAM`, `OBJE`). Free-text mentions of living relatives inside a deceased person's narrative `NOTE` biography—and photos shared between living and deceased individuals—are not automatically redacted. Always review free-text notes before sharing publicly.

## Security & Data Hygiene

- **Git-ignored private data:** Raw `.ged` exports (`data/*` except `.gitkeep`) and all generated outputs (`output/`, `dist/`) are git-ignored.
- **Synthetic test fixtures:** Automated tests use only synthetic data in `test/fixtures/synthetic.ts` so real family records are never committed or exposed.
- **XSS & URL sanitization:**
  - All HTML/XML/SVG output uses `escapeHtml()` / `escapeXml()` from `src/text.ts`.
  - Embedded `data.js` payloads escape `</script>` sequences.
  - External `WWW` links in generated sites are restricted to `http:` and `https:` URLs only.
- **Publish warning:** `npm run publish:site` prints an explicit warning whenever packaging a model built with `privacyMode === 'full'`.
