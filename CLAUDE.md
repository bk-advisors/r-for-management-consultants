# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

An educational course website — "R for Management Consultants" by BK Advisors — teaching R programming to global health professionals (no prior coding experience assumed). The course uses maternal and newborn health (MNH) data as its running example throughout all 9 chapters.

## Build Command

```bash
quarto render
```

Outputs the full website to `_site/`. The project uses `eval: false` globally (code is displayed but not executed during render), so R does not need to be installed to build the site.

## Content Generation Scripts (Python)

These are one-off automation scripts, not part of the normal build:

```bash
python generate_essays.py             # Pre-class essays → Word doc
python generate_whiteboard_diagrams.py # Chapter summary PNGs
python generate_youtube_metadata.py   # YouTube upload metadata
python generate_youtube_thumbnails.py  # 1280×720 thumbnail PNGs
```

Python dependencies: `python-docx`, `matplotlib`, `numpy`

## Architecture

### Dual-format chapter structure

Each chapter exists in two forms:

1. **Slide deck** at `ch0X-topic-name/index.qmd` — Reveal.js presentation with BKA branding
2. **Web chapter** at `chapters/ch0X.qmd` — Quarto HTML page that embeds the slide deck via iframe and adds a hands-on R workshop section

### Site configuration

`_quarto.yml` defines the four-part course structure, sidebar nav, HTML theme (Cosmo + `styles.scss`), and the global `eval: false` execution setting.

### R demo scripts

`demo-scripts/ch0X-*.R` are standalone scripts students run line-by-line in RStudio. They are **not** executed by Quarto — they exist purely as downloadable reference files. Each follows this header pattern:

```r
# ============================================================
#  Chapter N: Title
#  R for Management Consultants | BK Advisors
#
#  Live demo script — run line-by-line with Ctrl+Enter in RStudio
# ============================================================
```

## Conventions

### R variable naming (used consistently across all examples)

| Variable | Meaning |
|---|---|
| `facility_id` | F001, F002, … |
| `country` | Ethiopia, Tanzania, Malawi, Mozambique, Kenya |
| `facility_type` | Hospital / Health Center / Health Post |
| `staffing_level` | Adequate / Low |
| `nmr` | Neonatal Mortality Rate (per 1,000) |
| `mmr` | Maternal Mortality Ratio (per 100,000) |
| `anc_coverage` | Antenatal care coverage (0–100%) |

### R packages used

`tidyverse` (dplyr, ggplot2, tidyr, readr, stringr), `readxl`, `scales`, `patchwork`, `knitr`

### BK Advisors brand colors (SCSS variables in `styles.scss` and `ch01-why-r/custom.scss`)

Primary Blue `#005CB9`, Light Blue `#00A1DF`, Green `#83BD00`, Teal `#3E9B6E`, Red `#E24A3F`, Orange `#FA7650`, Amber `#F8A623`, Yellow `#FED141`

### Callout box color coding in chapters

Chapter `.qmd` files use Quarto callout blocks (`::: {.callout-note}`, etc.) color-coded by concept type. Follow existing patterns when adding new callouts.

## Key Files

- `_quarto.yml` — site config, nav structure, global execution settings
- `index.qmd` — course homepage
- `r-setup.qmd` — student R installation guide
- `speaker-notes.md` — instructor notes for all 9 chapters
- `styles.scss` — website-wide theme
- `ch01-why-r/custom.scss` — slide deck theme (shared pattern across all slide decks)
