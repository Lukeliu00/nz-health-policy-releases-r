# NZ Beehive Health Press Releases: Scraping, Enrichment & Theme Analysis

An end-to-end R data pipeline that extracts official New Zealand Government (Beehive.govt.nz) Health portfolio press releases, enriches ministerial metadata via the Wikipedia API, classifies policy topics using rule-based regular expressions, and visualizes topic distributions in an R Markdown report.

**[View Live HTML Report](https://Lukeliu00.github.io/nz-health-policy-releases-r/)** *(hosted via GitHub Pages)*

## Overview
- **Dataset:** 96 Health portfolio press releases collected from 4 saved Beehive.govt.nz listing pages (2023–2026 Coalition Government)
- **Tools:** R (`tidyverse`, `rvest`, `jsonlite`, `ggplot2`, R Markdown)
- **Pipeline:**
  1. **HTML Scraping:** Parsed release titles, dates, ministers, portfolios, and summaries using `rvest::html_elements()`, `purrr::map_df()`, and `stringr::str_squish()`.
  2. **Data Validation:** Removed duplicate records (`distinct()`) and audited missing values across key fields (`summarise()`).
  3. **API Enrichment:** Queried the Wikipedia API (`jsonlite`) to extract ministerial metadata and merged it via `left_join()`.
  4. **Rule-Based Text Classification:** Categorized press releases into 7 health policy themes using `dplyr::case_when()` and `stringr::str_detect()`.
  5. **Visualization:** Built a stacked horizontal bar chart (`ggplot2::geom_col()` + `coord_flip()`) comparing total release involvement and theme composition across ministers.

## Key Output
![Health Policy Theme Distribution](docs/theme_distribution.png)

## Repository Structure
- `docs/index.html` — Rendered self-contained R Markdown HTML report (includes full R code in the Appendix)
- `docs/theme_distribution.png` — Preview image of the stacked horizontal bar chart

## Notes
Originally developed as an applied data technologies project at the University of Auckland and packaged here as a reproducible R reporting sample.
