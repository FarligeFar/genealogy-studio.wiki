# Genealogy Studio

**Genealogy Studio** transforms a raw GEDCOM 5.5 / 5.5.1 (`.ged`) family history export into normalized data and presentable, zero-dependency outputs through a 6-stage pipeline.

> Source repository: [FarligeFar/genealogy-studio](https://github.com/FarligeFar/genealogy-studio) · License: MIT

## Pipeline Overview

| Stage | Purpose | Status | Guide |
| --- | --- | --- | --- |
| **Stage 1** | Core Parser, Normalized Model, Privacy Filter & Data Quality Report | Complete | [[Stage 1 — Parser & Quality\|Stage-1-Parser-and-Quality]] |
| **Stage 2** | Printable Family Book (Self-contained HTML + Print CSS → PDF) | Complete | [[Stage 2 — Printable Book\|Stage-2-Printable-Book]] |
| **Stage 3** | Visual Charts & Posters (SVG / PDF) | Complete | [[Stage 3 — Visual Charts\|Stage-3-Visual-Charts]] |
| **Stage 4** | Interactive Static Family Website & Local Media Cache | Complete | [[Stage 4 — Website & Media Cache\|Stage-4-Interactive-Website-and-Media-Cache]] |
| **Stage 5** | Slide Decks & Branch Stories | Planned | — |
| **Stage 6** | Data Quality Toolbox (sniffer tools for notes, tags, duplicates, fuzzy places & free-text privacy review) | Planned | — |

## Key Principles

- **Zero runtime dependencies** — Built with TypeScript and Node.js built-ins only.
- **Privacy by default** — Living individuals are masked (`redact`) or omitted (`exclude`) before artifacts are generated, with historical-ancestor inference to avoid over-redacting older generations.
- **Localized outputs (`en` / `da`)** — Code, types, and CLI flags remain in English while generated books, charts, and websites support English and Danish via `--lang en|da`.
- **Safe & reproducible** — Raw `.ged` exports (`data/`) and generated artifacts (`output/`) are git-ignored; automated tests use synthetic fixtures only.

## Quick Start

```bash
npm install
npm test

# Validate your GEDCOM export
npm run validate -- data/family.ged

# Stage 1: Parse into output/models/redact/model.json & report.md
npm run stage1 -- --input data/family.ged

# Stage 2: Printable HTML family book
npm run stage2 -- --lang en

# Stage 3: Vector SVG poster + HTML print wrapper
npm run stage3 -- --type fan --lang en --page a3 --photos

# Stage 4: Local media cache + interactive static website
npm run stage4 -- --root I1 --lang en --theme classic
```

## Wiki Navigation

- [[Getting Started|Getting-Started]]
- [[Architecture & Data Model|Architecture-and-Data-Model]]
- [[Privacy & Security|Privacy-and-Security]]
- [[Stage 1 — Parser & Quality|Stage-1-Parser-and-Quality]]
- [[Stage 2 — Printable Book|Stage-2-Printable-Book]]
- [[Stage 3 — Visual Charts|Stage-3-Visual-Charts]]
- [[Stage 4 — Website & Media Cache|Stage-4-Interactive-Website-and-Media-Cache]]
- [[Localization & Testing|Localization-and-Testing]]
