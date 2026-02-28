# R for Management Consultants

**A Practical Introduction to R Programming for Global Health Professionals**
Developed by [BK Advisors](https://bk-advisors.com)

**Live site:** [bk-advisors.github.io/r-for-management-consultants](https://bk-advisors.github.io/r-for-management-consultants/)

---

This course teaches R programming from scratch, tailored for management consultants working in global health. Across 9 chapters, learners build a complete data analysis toolkit — from writing their first line of R code to producing publication-quality charts and reproducible reports for stakeholders.

**No prior programming experience required.** Basic familiarity with Excel or Google Sheets is sufficient.

## Course Structure

### Part I: Getting Started
| Ch | Title | Focus |
|----|-------|-------|
| 1 | Why R for Management Consultants | Motivation, installing R + RStudio, first commands |
| 2 | R Building Blocks | Vectors, data types, functions, packages |

### Part II: Working with Data
| Ch | Title | Focus |
|----|-------|-------|
| 3 | Importing & Exploring Data | `read_csv`, tibbles, summary, missing values |
| 4 | Data Transformation with dplyr | Pipes, `filter`, `select`, `mutate`, `summarise`, `group_by` |
| 5 | Reshaping & Joining Datasets | `pivot_longer`/`wider`, joins, string basics |

### Part III: Visualization & Analysis
| Ch | Title | Focus |
|----|-------|-------|
| 6 | Data Visualization with ggplot2 | Grammar of graphics, geoms, aesthetics |
| 7 | Publication-Quality Charts | Themes, faceting, multi-panel layouts, exporting |
| 8 | Descriptive Statistics for Consultants | Means, proportions, confidence intervals, regression basics |

### Part IV: Communication
| Ch | Title | Focus |
|----|-------|-------|
| 9 | Reproducible Reports with Quarto | Code chunks, inline R, rendering to HTML/PDF/DOCX |

## The Consultant's R Workflow

```
Import → Transform → Visualize → Analyze → Communicate
(Ch 3)    (Ch 4–5)    (Ch 6–7)    (Ch 8)      (Ch 9)
```

## R Packages Used

`tidyverse` (dplyr, ggplot2, tidyr, readr, stringr) · `readxl` · `scales` · `patchwork` · `knitr`

## Companion Course

This course is a companion to the **Inference and Intervention** course on causal models for MNH program analysis. The R skills here provide the foundation for that course's data visualization, manipulation, and statistical analysis workshops.

## Repository Structure

```
chapters/          # Chapter content pages (ch01.qmd – ch09.qmd)
ch0X-topic-name/   # Reveal.js slide deck for each chapter
demo-scripts/      # Standalone R scripts for live classroom demos
whiteboard-diagrams/  # Chapter summary diagrams
_quarto.yml        # Site configuration
styles.scss        # BK Advisors brand theme
```

## Building the Site Locally

Requires [Quarto](https://quarto.org) 1.8+ and R with `knitr` and `rmarkdown`.

```bash
quarto render
```

Output is written to `_site/`. The site is deployed automatically to GitHub Pages on every push to `main` via GitHub Actions.
