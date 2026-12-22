# Genealogy Studio

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/FarligeFar/genealogy-studio/social-preview.png" alt="Genealogy Studio" width="760">
</p>

> Transform a raw **GEDCOM 5.5 / 5.5.1 / 7.0 (`.ged`)** family history export into normalized data and presentable, zero-dependency outputs through a 6-stage pipeline.

[![License: MIT](https://img.shields.io/badge/license-MIT-6b4c35.svg)](https://github.com/FarligeFar/genealogy-studio/blob/main/LICENSE)
[![Runtime Deps: 0](https://img.shields.io/badge/runtime%20deps-0-4a6b82.svg)](#key-principles)
[![Tests: 92 passing](https://img.shields.io/badge/tests-92%20passing-2e7d32.svg)](Localization-and-Testing)
[![Coverage: 94.99%](https://img.shields.io/badge/line%20coverage-94.99%25-2e7d32.svg)](Localization-and-Testing)
[![Locales: EN / DA](https://img.shields.io/badge/locales-EN%20%7C%20DA-9b5a5a.svg)](Localization-and-Testing)

---

## Pipeline Overview

| Stage | Output | Status | Guide |
| --- | --- | --- | --- |
| **Stage 1** | Normalized JSON model, privacy filter & data quality report | Complete | [[Stage 1 — Parser & Quality\|Stage-1-Parser-and-Quality]] |
| **Stage 2** | Printable HTML family book (A4 Print-to-PDF) | Complete | [[Stage 2 — Printable Book\|Stage-2-Printable-Book]] |
| **Stage 3** | Vector SVG posters (`pedigree`, `fan`, `descendants`, `bowtie`) | Complete | [[Stage 3 — Visual Charts\|Stage-3-Visual-Charts]] |
| **Stage 4** | Interactive static website & atomic local media cache | Complete | [[Stage 4 — Website & Media Cache\|Stage-4-Interactive-Website-and-Media-Cache]] |
| **Stage 5** | Self-contained HTML5 slide decks & branch stories (16:9 + PDF) | Complete | [[Stage 5 — Slide Decks\|Stage-5-Slide-Decks]] |
| **Stage 6** | Data Quality Toolbox (7 read-only sniffers + interactive dashboard) | Complete | [[Stage 6 — Quality Toolbox\|Stage-6-Quality-Toolbox]] |

## Key Principles

- **Zero runtime dependencies** — TypeScript and Node.js built-ins only.
- **Privacy by default** — Living individuals are masked (`redact`) or omitted (`exclude`) before artifacts are generated, with historical-ancestor inference to prevent over-redacting older generations.
- **Localized outputs (`en` / `da`)** — Code, types, and CLI flags remain in English while generated books, charts, websites, and slide decks support English and Danish via `--lang en|da`.
- **Safe & reproducible** — Raw `.ged` exports (`data/`) and generated artifacts (`output/`) are git-ignored; automated tests use synthetic fixtures only.

## Quick Start

```bash
npm install
npm test

# Stage 1: Parse GEDCOM -> output/models/redact/model.json & report.md
npm run stage1 -- --input data/family.ged

# Stage 2: Printable HTML family book
npm run stage2 -- --lang en

# Stage 3: Vector SVG poster + HTML print wrapper
npm run stage3 -- --type fan --lang en --page a3 --photos

# Stage 4: Local media cache + interactive static website
npm run stage4 -- --root I1 --lang en --theme classic

# Stage 5: Self-contained HTML5 slide deck / branch story
npm run stage5 -- --mode highlights --lang en --theme classic

# Stage 6: Read-only data quality toolbox (md + json + interactive html)
npm run stage6 -- --lang en --theme classic
```

## Wiki Contents

| Section | Pages |
| --- | --- |
| **Foundations** | [[Getting Started\|Getting-Started]] · [[Architecture & Data Model\|Architecture-and-Data-Model]] · [[Privacy & Security\|Privacy-and-Security]] |
| **Stages 1–6** | [[Stage 1\|Stage-1-Parser-and-Quality]] · [[Stage 2\|Stage-2-Printable-Book]] · [[Stage 3\|Stage-3-Visual-Charts]] · [[Stage 4\|Stage-4-Interactive-Website-and-Media-Cache]] · [[Stage 5\|Stage-5-Slide-Decks]] · [[Stage 6\|Stage-6-Quality-Toolbox]] |
| **Engineering** | [[Localization & Testing\|Localization-and-Testing]] |
