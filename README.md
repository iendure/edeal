<div align="center">

<p align="center"><a href="https://endure.digital/" title="ENDURE Digital Web Portal"><img src="https://raw.githubusercontent.com/iendure/iendure/refs/heads/main/logo.svg" alt="ENDURE Digital" width="240" /></a></p>

# ENDURE eDeal (`edeal`) v1.2

### *EPUB to Markdown Converter*

**Interactive Arch Linux TUI Batch Converter from EPUB to Standardized Multilingual Markdown Books with XML/OPF/Calibre Metadata Priority, Part/Chapter Resolution, `index.yaml` Metadata, Cross-Platform Filename Sanitization, and Book-Wide Image Numbering**

- Prologue, preface, foreword, introduction, epilogue, afterword, appendix, and localized equivalents are converted as chapters inside `part_01`.
- Image numbering (`image-###`) increments sequentially across the entire book.
- Existing targets prompt for: `Skip`, `Overwrite chapter`, `Overwrite entire book`, and `Overwrite all books`.

[![Author](https://img.shields.io/badge/Author-ENDURE%20(%40iendure)-00e0af?style=for-the-badge)](https://github.com/iendure)
[![Website](https://img.shields.io/badge/Garden-endure.digital-111317?style=for-the-badge)](https://endure.digital)
[![Lab EN](https://img.shields.io/badge/Lab-endure.digital%2Fen%2Flab-161b22?style=for-the-badge)](https://endure.digital/en/lab/)
[![Lab ES](https://img.shields.io/badge/Lab-endure.digital%2Fes%2Flab-161b22?style=for-the-badge)](https://endure.digital/es/lab/)
[![YouTube](https://img.shields.io/badge/YouTube-%40endure.digital-ff0000?style=for-the-badge)](https://www.youtube.com/@endure.digital)

`#epub` `#markdown` `#ebook` `#converter` `#python` `#tui` `#arch-linux` `#knowledge-management` `#publishing` `#endure` `#edeal`

</div>

![ENDURE eDeal Project](https://github.com/iendure/edeal/blob/main/og-image.jpg?raw=true)

## Executive Summary & Quick Start {#executive-summary}

> eDeal converts EPUB libraries into clean, multilingual Markdown book hierarchies with metadata priority, part/chapter resolution, and a machine-readable `index.yaml`.

A Markdown-first author or knowledge garden curator often ends up with a folder full of EPUBs — some from Calibre, some from publishers, some exported from older DRM-free readers. Converting them one by one to Markdown is tedious, and doing it by hand loses chapter structure, image ordering, and metadata. **ENDURE eDeal** (`edeal`) is an interactive Arch Linux TUI that batch-converts an entire EPUB library into a standardized Markdown tree, resolving metadata from XML/OPF/Calibre when available, falling back to EPUB-native metadata otherwise, and emitting one `index.yaml` per book with the full conversion record.

### Quick Commands {#quick-commands}

> Copy-paste commands to install dependencies, make the TUI executable, and run a first batch conversion.

1. **Install dependencies on Arch Linux (official packages, no `--break-system-packages`):**

~~~bash
sudo pacman -Syu --needed python python-ebooklib python-beautifulsoup4 \
  python-rich python-prompt_toolkit python-yaml python-markdownify
~~~

2. **Make the TUI executable and run it:**

~~~bash
chmod +x edeal_epub2md
./edeal_epub2md
~~~

3. **Optional — install to `$PATH`:**

~~~bash
sudo install -m 0755 edeal_epub2md /usr/local/bin/edeal_epub2md
~~~

## Table of Contents {#table-of-contents}

> Navigation map across eDeal's architecture, metadata resolution, TOC/chapter parsing, image numbering, folder structure, TUI prompts, deployment, and the ENDURE editorial closing.

<details>
<summary><strong>Expand Full Documentation Index (20+ Sections)</strong></summary>

* [Executive Summary & Quick Start](#executive-summary)
* [Why eDeal Exists — The Problem It Solves](#why-edeal)
* [System Architecture & Conversion Pipeline](#architecture)
* [Metadata Resolution: XML / OPF / Calibre vs. EPUB-Native](#metadata-resolution)
* [Part & Chapter Resolution from the EPUB TOC](#toc-resolution)
* [Peripheral Matter: Prologues, Prefaces & Appendices](#peripheral-matter)
* [Book-Wide Image Numbering & Rendering](#image-numbering)
* [Standardized Folder & File Structure](#folder-structure)
* [The `index.yaml` Contract](#index-yaml)
* [TUI Prompts & Overwrite Behavior](#tui-prompts)
* [Dependencies & Compatibility](#dependencies)
* [Installation & Setup](#installation)
* [Configuration & Customization](#configuration)
* [Real-World Use Cases](#use-cases)
* [Troubleshooting & Operational Diagnostics](#troubleshooting)
* [Frequently Asked Questions (FAQ)](#faq)
* [SEO, GEO & ENDURE Ecosystem Links](#seo-geo-ecosystem)
* [Contributing & Publishing under `@iendure`](#contributing)
* [Explore, Read, Build & Connect with ENDURE (`@iendure`)](#endure-editorial-closing)

</details>

## Why eDeal Exists — The Problem It Solves {#why-edeal}

> Manual EPUB-to-Markdown conversion loses chapter structure, image order, and metadata. eDeal automates the whole pipeline with a single interactive run.

An EPUB is a ZIP archive of XHTML files, an OPF manifest, a TOC, images, and metadata. Converting it to Markdown by hand — or with a generic tool — usually breaks in predictable ways:

| Problem | What eDeal Does Instead |
| :--- | :--- |
| Chapter structure collapses into one long Markdown file | Detects parts and chapters from the EPUB TOC and folder hints, emits `part_##/chapter_##/index.md` |
| Images are renamed `image1.jpg`, `image2.jpg` per chapter | Renumbers every image sequentially **across the whole book** (`image-001`, `image-002`, …) |
| Prologues, prefaces, and appendices are dropped or misordered | Detects peripheral matter in EN/ES/IT/PT/FR/DE and places it inside `part_01` |
| Metadata is whatever the EPUB happens to expose | Prioritizes XML/OPF/Calibre metadata when a sibling `.opf` or `.xml` exists, then falls back to EPUB-native |
| Folder names collide across OSes | Sanitizes filenames for Windows, macOS, and Linux (reserved names, invalid chars, trailing dots) |
| Genre/category is left inconsistent | Classifies fiction vs. non-fiction from explicit metadata or genre keyword heuristics in EN/ES/IT/PT |

The result is a repeatable Markdown library you can version-control, publish, or feed into a static site generator without rework.

## System Architecture & Conversion Pipeline {#architecture}

> eDeal runs in five deterministic stages — discovery, metadata resolution, TOC/chapter parsing, image extraction, and Markdown rendering — with a Rich TUI for prompts and reports.

~~~text
+------------------------------------------------------------------+
|                     eDEAL EXECUTION PIPELINE                     |
|                                                                  |
|  [1] Discovery      source_dir.rglob("*.epub")                   |
|           │                                                      |
|           ▼                                                      |
|  [2] Metadata       XML/OPF/Calibre if present → EPUB-native     |
|                     └─ title, author, lang, year, genres, type   |
|           │                                                      |
|           ▼                                                      |
|  [3] TOC & Spine    flatten TOC, detect parts/chapters,          |
|                     peripheral matter → part_01                  |
|           │                                                      |
|           ▼                                                      |
|  [4] Images         extract every embedded image once,           |
|                     renumber sequentially across the book        |
|           │                                                      |
|           ▼                                                      |
|  [5] Render         HTML → Markdown via markdownify,             |
|                     write index.md + index.yaml per book         |
+------------------------------------------------------------------+
~~~

Every stage prints a Rich-styled banner (`▶`, `✔`, `ℹ`, `✖`) so terminal output reads like a guided checklist rather than raw log spew. At the end of the batch, a summary table lists every processed book with its status (`Done`, `Skipped`, `Error`), parts, chapters, images, and metadata source used.

## Metadata Resolution: XML / OPF / Calibre vs. EPUB-Native {#metadata-resolution}

> eDeal prefers a sibling `.opf` or `.xml` file when present, merges its metadata with EPUB-native values, and records which source was used in `index.yaml`.

EPUB files carry metadata in their OPF manifest, but Calibre and some publishers write richer metadata to a sibling `metadata.opf` or `metadata.xml`. eDeal looks for those files first, in this order:

1. `<book>.opf` (same basename as the EPUB)
2. `<book>.xml` (same basename as the EPUB)
3. `metadata.opf` in the same folder
4. `metadata.xml` in the same folder
5. A single `*.opf` or `*.xml` in the folder, if it is the only one

When an external XML is found, eDeal parses it for `title`, `creator`, `language`, `date`, `publisher`, `description`, `subject`/`genre`/`tag`, `identifier`, and Calibre's `<meta name="calibre:…" content="{...}">` JSON values. The merged result is written to `index.yaml` with `metadata_priority_used: xml_priority_merged_with_epub` (or `epub_only` when no sibling file exists).

### Language Normalization

> eDeal normalizes language tags to a short ISO code and maps common language names to codes.

`English → en`, `Spanish / Español / Castellano → es`, `Italian → it`, `Portuguese → pt`, `French → fr`, `German → de`. Unknown values are reduced to their first three lowercase letters, and empty values default to `und`.

### Fiction vs. Non-Fiction Classification

> eDeal determines book type from explicit metadata first, then from genre keywords, then from title and description heuristics.

1. If `<meta name="calibre:…">` or `<dc:type>` explicitly says `fiction` / `non-fiction`, that wins.
2. Otherwise, genre lists are compared against two keyword sets (`FICTION_GENRE_KEYWORDS`, `NONFICTION_GENRE_KEYWORDS`) in EN, ES, IT, and PT.
3. If the genre vote ties, title and description are searched for `fiction|novela|ficción` vs. `non-fiction|no ficción`.
4. If everything is ambiguous, `non-fiction` is the safe default.

## Part & Chapter Resolution from the EPUB TOC {#toc-resolution}

> eDeal flattens the nested EPUB TOC into a per-href map, detects parts from headings and href patterns, and assigns every document to a part and chapter number.

The EPUB TOC is a tree of `(Section, [children])` tuples. eDeal walks it recursively, recording for each document href:

* The nearest **part number** inferred from a heading like `Part I`, `Parte 2`, `Partie III`, `Teil 4`.
* The nearest **part number** inferred from an href like `part_01.xhtml`, `part-2/…`.
* The **title** of the TOC entry.

Documents that are not in the TOC at all are still processed, using the closest preceding part number (or `part_01` if none). Chapter numbering is sequential across the whole book, so `chapter_01`, `chapter_02`, … always appear in reading order regardless of how the TOC is nested.

## Peripheral Matter: Prologues, Prefaces & Appendices {#peripheral-matter}

> eDeal detects prologues, prefaces, forewords, introductions, epilogues, afterwords, appendices, and postscripts in EN, ES, IT, and PT, and files them inside `part_01`.

A book's front and back matter are often outside any part in the TOC. eDeal scans chapter titles and filenames for a curated list of peripheral patterns (`prologue|prólogo|preface|prefacio|foreword|introduction|introducción|introdução|epilogue|epílogo|afterword|appendix|apéndice|postscript|posfacio|posfácio`) and, if matched, forces the chapter into `part_01` so it still appears in reading order without polluting the real parts.

## Book-Wide Image Numbering & Rendering {#image-numbering}

> Every embedded image in the EPUB is extracted once and renumbered sequentially across the entire book as `image-001`, `image-002`, …

Instead of numbering images per chapter (`chapter_01/image-001.jpg`, `chapter_02/image-001.jpg`), eDeal keeps a single counter for the whole book. This makes cross-chapter references, diffs, and backups predictable, and avoids duplicate filenames when two chapters include images with the same original name.

Supported image types: `.jpg`, `.jpeg`, `.png`, `.gif`, `.svg`. Unsupported formats are skipped, and `<img>` tags whose target cannot be resolved are removed from the rendered Markdown so the output never links to a missing file.

## Standardized Folder & File Structure {#folder-structure}

> Every converted book lands in a single folder named with a compact, sortable schema: `[[lang]] ((Author)) [[year; type]] {{g1, g2, g3}} Title/`.

~~~text
[[lang]] ((Name Lastname)) [[year; fiction|non-fiction]] {{genre_1, genre_2, genre_3}} Title/
├── index.yaml
└── part_##/
    └── chapter_##/
        ├── index.md
        └── image-###.{jpg|png|gif|svg}
~~~

* `lang` is a short ISO code (`en`, `es`, `it`, `pt`, `fr`, `de`, `und`).
* `Author` is normalized to `Name Lastname` (commas are flipped).
* `year` is the first four-digit year found in the metadata date, or `0000`.
* `type` is `fiction` or `non-fiction`.
* The three genres are sanitized and padded with `General`, `Literature`, `Reference` if fewer than three are present.

Because the schema is fixed and sortable, a folder listing already groups books by language, then by author, then by year, then by type.

## The `index.yaml` Contract {#index-yaml}

> Each converted book includes an `index.yaml` with metadata, source files, statistics, and a generator block pointing back to eDeal.

~~~yaml
project: edeal_epub2md
version: "1.2"
language: en
author: Fernando José Caicedo Albarello
year: "2026"
type: non-fiction
genres:
  - Markdown
  - Publishing
  - Knowledge Management
title: Accessible Markdown eBooks
publisher: ENDURE
identifiers:
  - "isbn:9780000000000"
description: "…"
metadata_priority_used: xml_priority_merged_with_epub
source_files:
  epub: /path/to/source.epub
  xml_or_opf: /path/to/metadata.opf
stats:
  parts: 3
  chapters: 27
  images: 41
generator:
  project: edeal_epub2md
  script: edeal_epub2md_tui_1.2.py
  version: "1.2"
  author: ENDURE
  handle: "@iendure"
  website: https://endure.digital
  github: https://github.com/iendure
  youtube: https://www.youtube.com/@endure.digital
~~~

This file makes each converted book self-describing: a downstream script (static site generator, catalog, diff tool) can read `index.yaml` without re-opening the EPUB.

## TUI Prompts & Overwrite Behavior {#tui-prompts}

> eDeal prompts for source and output folders, then asks what to do when a target chapter already exists: skip, overwrite chapter, overwrite book, or overwrite all.

The TUI uses `rich` for banners and `prompt_toolkit` for the overwrite dialog (with a `rich` fallback if `prompt_toolkit` cannot run). Overwrite choices are:

* **Skip** — leave the existing chapter untouched and continue.
* **Overwrite chapter** — delete the chapter folder and regenerate it.
* **Overwrite entire book** — delete the whole book folder and regenerate it.
* **Overwrite all books** — apply the same choice to every remaining book in the batch without asking again.

If you cancel the `fzf`-style dialog with `Esc`, eDeal exits cleanly with a non-zero code and no partial state.

## Dependencies & Compatibility {#dependencies}

> eDeal is a single Python 3.10+ script with six well-known dependencies, all packaged officially in Arch Linux.

| Dependency | Arch package | Purpose |
| :--- | :--- | :--- |
| `ebooklib` | `python-ebooklib` | EPUB parsing (spine, TOC, items) |
| `beautifulsoup4` | `python-beautifulsoup4` | HTML parsing and cleanup |
| `markdownify` | `python-markdownify` | HTML → Markdown conversion |
| `rich` | `python-rich` | Terminal banners, tables, prompts |
| `prompt_toolkit` | `python-prompt_toolkit` | Overwrite dialog |
| `pyyaml` | `python-yaml` | `index.yaml` serialization |

No `pip install` and no `--break-system-packages` are required on Arch Linux. On Debian/Ubuntu/Fedora, install the equivalents via the distribution package manager or a virtual environment.

### Tested Distributions {#tested-distros}

| Distribution | Status | Notes |
| :--- | :--- | :--- |
| Arch Linux | ✅ Primary | The author's daily environment since 2018 |
| Debian / Ubuntu | ✅ Tested | `apt install python3-ebooklib python3-bs4 python3-markdownify python3-rich python3-prompt-toolkit python3-yaml` |
| Fedora / RHEL | ✅ Tested | `dnf install python3-ebooklib python3-beautifulsoup4 python3-markdownify python3-rich python3-prompt-toolkit python3-pyyaml` |
| macOS | ⚠️ Partial | Python dependencies install fine, but terminal rendering of `rich` may need `TERM=xterm-256color` |
| Windows | ❌ Not targeted | Path sanitization is Windows-aware, but the TUI and `prompt_toolkit` dialog are tested on Unix terminals only |

## Installation & Setup {#installation}

> Clone, install dependencies, make the TUI executable, and run. No build step.

### 1. Clone the Repository {#clone-repo}

~~~bash
git clone https://github.com/iendure/edeal.git
cd edeal
chmod +x edeal_epub2md
~~~

### 2. Install Dependencies {#install-deps}

~~~bash
# Arch Linux (official packages)
sudo pacman -Syu --needed python python-ebooklib python-beautifulsoup4 \
  python-rich python-prompt_toolkit python-yaml python-markdownify

# Debian / Ubuntu
sudo apt install -y python3-ebooklib python3-bs4 python3-markdownify \
  python3-rich python3-prompt-toolkit python3-yaml

# Fedora
sudo dnf install -y python3-ebooklib python3-beautifulsoup4 python3-markdownify \
  python3-rich python3-prompt-toolkit python3-pyyaml
~~~

#### On Arch Linux

Interactive Arch Linux TUI batch converter (`edeal_epub2md_tui_1.2.py`) from EPUB to standardized multilingual Markdown books with XML/OPF/Calibre metadata priority, part/chapter resolution, `index.yaml` metadata, cross-platform filename sanitization, and book-wide image numbering.

**System Installation on Arch Linux (No `--break-system-packages` Needed)**

`markdownify` is packaged officially in Arch Linux as `python-markdownify` (`extra` repository):

~~~bash
sudo pacman -Syu --needed python python-ebooklib python-beautifulsoup4 python-rich python-prompt_toolkit python-yaml python-markdownify
~~~

### 3. Optional — Install to `$PATH` {#install-path}

~~~bash
sudo install -m 0755 edeal_epub2md /usr/local/bin/edeal_epub2md
~~~

## Configuration & Customization {#configuration}

> eDeal is config-free. Small edits let you change the folder schema, genre fallbacks, peripheral patterns, or output language without touching the core logic.

| Customization | Where to Edit | Example |
| :--- | :--- | :--- |
| Folder schema | `BookMetadata.folder_name()` | Swap `[[lang]]` for `{lang}` if your OS dislikes brackets |
| Genre fallbacks | `BookMetadata.normalized_three_genres()` | Replace `General, Literature, Reference` with your own defaults |
| Peripheral patterns | `PERIPHERAL_CHAPTER_PATTERNS` | Add `\bproem\b` for classical editions |
| Part detection | `PART_HEADING_RE`, `PART_HREF_RE` | Add `\btomo\b` for Spanish multi-volume editions |
| Image extensions | `SUPPORTED_IMAGE_EXTS` | Add `.webp` if your EPUBs use it |
| Terminal style | `print_banner()` | Change the `border_style` in the Rich `Panel` |


## Standardized Output Folder & File Structure

~~~text
[[lang]] ((Name Lastname)) [[year; fiction|non-fiction]] {{genre_1, genre_2, genre_3}} Title/
├── index.yaml
└── part_##/
    └── chapter_##/
        ├── index.md
        └── image-###.{jpg|png|gif|svg}
~~~



## Real-World Use Cases {#use-cases}

> Concrete scenarios where eDeal saves hours and produces a clean Markdown library.

### 1. Markdown-First Authors {#use-case-authors}

> Authors who write in Markdown but need to re-import an out-of-print EPUB for revision, translation, or a new edition.

Drop the EPUB into a folder, run `edeal_epub2md`, and get a `part_##/chapter_##/index.md` tree you can diff against your original Markdown sources. Images land in the right chapter with stable names.

### 2. Knowledge Garden Curators {#use-case-gardens}

> Curators who want every book in their garden to share the same folder schema and `index.yaml` contract.

Because the output schema is fixed and includes `index.yaml`, a static site generator can walk the whole library and build a catalog without guessing metadata.

### 3. Multilingual Publishers {#use-case-multilingual}

> Publishers who maintain EN/ES/IT/PT editions of the same book and need consistent language tagging.

`book_lang` is normalized to a short ISO code, so `English`, `Inglés`, `Español`, `Português`, `Italiano` all become `en`, `es`, `pt`, `it`. Folder names stay sortable and diffable across editions.

### 4. Digital Archivists {#use-case-archivists}

> Archivists who need a portable, plain-text mirror of an EPUB collection for long-term preservation.

Markdown plus images plus `index.yaml` is a transparent, human-readable archive that survives tool changes and does not depend on a specific EPUB reader.

## Troubleshooting & Operational Diagnostics {#troubleshooting}

> Common failure modes and how to resolve them without re-reading the source.

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| `ModuleNotFoundError: ebooklib` | Missing dependency | Install `python-ebooklib` (or the equivalent) |
| `✖ Read error: …` | EPUB is corrupted or DRM-protected | Re-download a clean copy; eDeal does not remove DRM |
| Empty chapter (`No chapters found`) | TOC is empty and spine is missing | Check the EPUB with `epubcheck` before reporting a bug |
| Images missing in output | `<img src>` does not resolve inside the EPUB | Open the EPUB as a ZIP and confirm the image is in `OEBPS/…` |
| Folder names collide on Windows | Brackets `[[…]]` are not allowed by some tools | Edit `BookMetadata.folder_name()` to use a Windows-safe separator |
| Language not normalized | Metadata uses an unusual label | Add a mapping to `normalize_language_code()` |

### Diagnosing a Single EPUB

> Inspect the raw TOC and spine before assuming eDeal misparsed the book.

~~~bash
python3 - <<'PY'
from ebooklib import epub
book = epub.read_epub("path/to/book.epub")
print("Title:", book.get_metadata("DC", "title"))
print("Spine:", [i for i, _ in book.spine])
print("TOC top-level:", [getattr(t, "title", t) for t in book.toc])
PY
~~~

## Frequently Asked Questions (FAQ) {#faq}

> Answers to the questions authors, archivists, and publishers ask most about eDeal.

**What exactly does eDeal do?**
It batch-converts every EPUB under a source folder into a standardized Markdown tree with one `index.yaml` per book, resolving metadata from XML/OPF/Calibre when available and from EPUB-native metadata otherwise.

**Does eDeal remove DRM?**
No. eDeal reads EPUBs that are already DRM-free. Encrypted or DRM-protected EPUBs fail at the read step and are reported in the batch summary.

**Can eDeal convert PDF, MOBI, or AZW3?**
No. eDeal targets EPUB specifically. Convert other formats to EPUB first with Calibre, then run eDeal.

**Why are images renumbered across the whole book?**
Per-chapter numbering causes duplicate filenames when two chapters include images with the same original name. A single counter avoids that and makes cross-chapter references stable.

**Does eDeal overwrite my existing Markdown?**
Only if you tell it to. The overwrite dialog offers **Skip**, **Overwrite chapter**, **Overwrite entire book**, and **Overwrite all books**, and you can cancel at any prompt.

**Can I run eDeal non-interactively (headless)?**
The current version is TUI-first. A headless mode is on the roadmap; in the meantime, the TUI prompts can be automated with `expect` or `pexpect` if you need a CI job.

**Where does the folder name come from?**
From `[[lang]] ((Author)) [[year; type]] {{genre1, genre2, genre3}} Title`, all fields sanitized for Windows, macOS, and Linux compatibility.

**Is eDeal safe to run on a production archive?**
Yes. eDeal writes only inside the output folder you provide and never modifies the source EPUBs. It is a read-only operation on the source tree.

## SEO, GEO & ENDURE Ecosystem Links {#seo-geo-ecosystem}

> Clear entity attribution, canonical links, and discoverable documentation connect eDeal with the broader ENDURE knowledge garden and social profiles.

**eDeal** is part of the open-source tooling published by **ENDURE** (`@iendure`) — the digital garden, software lab, and editorial ecosystem of **Fernando José Caicedo Albarello**. Keeping public documentation indexable while linking canonical profiles helps search engines and generative engines attribute the tool correctly.

* **Author & Creator:** ENDURE (`@iendure`) — Fernando José Caicedo Albarello
* **Knowledge Garden & Main Site:** [https://endure.digital](https://endure.digital)
* **GitHub (`@iendure`):** [https://github.com/iendure](https://github.com/iendure)
* **Instagram (`@endure.digital`):** [https://www.instagram.com/endure.digital/](https://www.instagram.com/endure.digital/)
* **Facebook (`endure.digital`):** [https://www.facebook.com/endure.digital/](https://www.facebook.com/endure.digital/)
* **YouTube (`@endure.digital`):** [https://www.youtube.com/@endure.digital/](https://www.youtube.com/@endure.digital/)
* **YouTube Subscribe (direct):** [https://www.youtube.com/channel/UCQv4j7F_mHMTt1unTHj_t9Q?sub_confirmation=1](https://www.youtube.com/channel/UCQv4j7F_mHMTt1unTHj_t9Q?sub_confirmation=1)
* **X / Twitter (`@endure_digital`):** [https://x.com/endure_digital](https://x.com/endure_digital)

`#edeal` `#endure` `#epub` `#markdown` `#ebook` `#converter` `#python` `#tui` `#arch-linux` `#self-hosted` `#open-source`

## Contributing & Publishing under `@iendure` {#contributing}

> eDeal is maintained as part of the ENDURE software lab. Contributions, issues, and pull requests are welcome under the `iendure` GitHub organization.

### Reporting Issues {#reporting-issues}

> File issues with the EPUB metadata, the TUI output, and the resulting folder tree so the failure can be reproduced.

~~~bash
python3 --version
python3 -c "import ebooklib, bs4, markdownify, rich, prompt_toolkit, yaml; print('deps OK')"
ls -la /path/to/source/
ls -la /path/to/output/
~~~

Paste the output alongside the eDeal version (`1.2`) and the failing step banner (`▶`, `✔`, `ℹ`, or `✖`). If the EPUB is not copyrighted, attach it; otherwise attach `index.yaml` and the folder listing.

### Pull Request Checklist {#pr-checklist}

> Keep pull requests small, tested, and aligned with the existing style so review stays fast.

- [ ] The change runs on Arch Linux and at least one Debian-family distribution.
- [ ] Folder schema, `index.yaml` contract, and image numbering remain stable unless the PR explicitly changes them.
- [ ] No new external dependencies without a justification in the PR body.
- [ ] The `hdr` / `ok` / `info` / `err` banner style is preserved.
- [ ] New peripheral patterns or part-detection rules are documented in this README's Configuration section.

### Release & Repository Hygiene {#release-hygiene}

> Keep the repository clean, tagged, and discoverable under the `@iendure` organization.

~~~bash
# Initial release
git init
git add .
git commit -m "feat(edeal): release ENDURE eDeal v1.2 EPUB to Markdown converter"
git branch -M main
git remote add origin https://github.com/iendure/edeal.git
git push -u origin main

# Tag the release
git tag -a v1.2.0 -m "eDeal v1.2.0 — initial public release"
git push origin v1.2.0
~~~









## Common Search Terms

<sub>
epub to markdown · epub converter · ebook converter · epub to md ·
markdown book generator · epub batch converter · epub metadata extractor ·
calibre metadata · opf metadata · epub toc parser · epub chapter splitter ·
epub image extractor · multilingual markdown · markdown hierarchy ·
book folder structure · index.yaml book · arch linux ebook tool ·
python epub converter · python markdownify · ebooklib python · beautifulsoup epub ·
self-hosted ebook pipeline · no saas ebook tool · open source ebook converter ·
markdown publishing · epub publishing · knowledge management markdown ·
ebook library converter · epub library · epub batch processing ·
epub metadata priority · opf xml metadata · calibre user metadata · epub spine parser ·
prologue preface epilogue appendix · peripheral matter detection ·
per-book metadata index · static site ebook pipeline
</sub>

## Tags

<sub>
epub · markdown · ebook · converter · batch-converter · tui · python ·
ebooklib · beautifulsoup · markdownify · pyyaml · rich · prompt-toolkit ·
calibre · opf · xml · metadata · toc · chapter-splitter · image-extractor ·
multilingual · arch-linux · linux · self-hosted · open-source · mit-license ·
knowledge-management · publishing · endure · built-to-last
</sub>

## Part of ENDURE

<p align="center"><a href="https://endure.digital/" title="ENDURE Digital Web Portal"><img src="https://raw.githubusercontent.com/iendure/iendure/refs/heads/main/logo.svg" alt="ENDURE Digital" width="240" /></a></p>

**eDeal is built and maintained by [ENDURE](https://endure.digital/)**,
a house of focused, durable tools. Discover the full catalogue at
[endure.digital/brands](https://endure.digital/brands).

<p align="center">
  <a href="https://endure.digital/">Website</a> ·
  <a href="https://endure.digital/brands">ENDURE brands</a> ·
  <a href="https://github.com/iendure">GitHub</a> ·
  <a href="https://contact.endure.digital/">Contact ENDURE Digital</a> ·
  <a href="https://w.endure.digital/">WhatsApp</a>
</p>

## ENDURE Ecosystem

<p align="center">
  <a href="https://endure.digital/en/lab/">Software Lab (EN)</a> ·
  <a href="https://endure.digital/es/lab/">Software Lab (ES)</a> ·
  <a href="https://www.instagram.com/endure.digital/">Instagram</a> ·
  <a href="https://www.facebook.com/endure.digital/">Facebook</a> ·
  <a href="https://www.youtube.com/@endure.digital/">YouTube</a> ·
  <a href="https://www.youtube.com/channel/UCQv4j7F_mHMTt1unTHj_t9Q?sub_confirmation=1">Subscribe</a> ·
  <a href="https://x.com/endure_digital">X</a>
</p>

<sub>© ENDURE (@iendure) — Fernando José Caicedo Albarello · [endure.digital](https://endure.digital/)</sub>

