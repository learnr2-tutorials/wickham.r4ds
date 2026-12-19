# Tutorials for R for Data Science

The wickham.r4ds package provides interactive tutorials on importing,
tidying, transforming, visualizing, and communicating data with the
tidyverse.

## Details

A collection of interactive tutorials, one per chapter, accompanying *R
for Data Science* by Hadley Wickham, Mine Çetinkaya-Rundel, and Garrett
Grolemund. Tutorials are built with the learnr2 package: Quarto
documents rendered to static web pages. Students do the work in their
own `analysis.qmd`, using AI, and submit evidence of each step.

## Tutorials

- **Data Visualization** (data-visualization): Chapter 1 — the penguins
  data, aesthetic mappings and geoms, global and local mappings, bar
  charts, histograms, density plots, box plots, stacked bars, and facets

- **Workflow: Basics** (workflow-basics): Chapter 2 — arithmetic,
  objects and vectors, comments, object names and errors, calling
  functions

- **Data Transformation** (data-transformation): Chapter 3 — filter,
  arrange, count, mutate, select, the pipe, group_by and summarize, .by,
  slice_max, aggregates and sample size

- **Workflow: Code Style** (workflow-code-style): Chapter 4 — names,
  spaces, pipes, the styler package, ggplot2 code style, long pipes,
  sectioning comments

- **Data Tidying** (data-tidying): Chapter 5 — tidy data, pivoting
  longer, many variables in column names, pivoting wider

- **Workflow: Scripts and Projects** (workflow-scripts-projects):
  Chapter 6 — scripts, render vs. the R Terminal, source of truth,
  working directory, relative and absolute paths, saving files with code

- **Data Import** (data-import): Chapter 7 — reading CSV files, missing
  values, non-syntactic names, column types and problems(), reading
  multiple files, writing CSV and RDS files, data entry

- **Workflow: Getting Help** (workflow-getting-help): Chapter 8 — Google
  and Stack Overflow, help pages, reprexes with the reprex package,
  dput()

- **Layers** (layers): Chapter 9 — aesthetic mappings, geoms, facets,
  stats, position adjustments, coordinate systems

- **Exploratory Data Analysis** (exploratory-data-analysis): Chapter 10
  — variation, unusual values, missing values, covariation of
  categorical and numerical variables, overplotting and 2d bins,
  removing a relationship with a model

- **Communication** (communication): Chapter 11 — labels, annotations,
  ggrepel, scales and guides, log and viridis scales, themes, patchwork
  layouts

- **Logical Vectors** (logical-vectors): Chapter 12 — comparisons,
  missing values, Boolean algebra, \\

- **Numbers** (numbers): Chapter 13 — counts and weighted counts,
  recycling, modular arithmetic, ranks, center, quantiles, spread,
  distributions, and positions

- **Strings** (strings): Chapter 14 — str_c(), str_glue(), and
  str_flatten(); separating strings into rows and columns, and debugging
  the separation; str_length() and str_sub(); encodings, accented
  letters, and locale-dependent sorting

- **Regular Expressions** (regular-expressions): Chapter 15 — pattern
  basics, str_detect() and str_count(), case sensitivity and flags,
  quantifiers, character classes, back references, anchors, precedence,
  testing a pattern

- **Factors** (factors): Chapter 16 — factor levels, ordering by
  frequency and by another variable, recoding, lumping, and collapsing
  levels, ordered factors

- **Dates and Times** (dates-and-times): Chapter 17 — date-times from
  components, rounding, day-of-week and minute components, periods and
  durations, time zones

- **Missing Values** (missing-values): Chapter 18 — last observation
  carried forward, NaN, fixed values, implicit missing values made
  explicit by pivoting and complete(), anti-joins, empty groups with
  .drop = FALSE

- **Joins** (joins): Chapter 19 — primary and foreign keys, mutating and
  filtering joins, join_by(), cross, inequality, rolling, and overlap
  joins

- **Spreadsheets** (spreadsheets): Chapter 20 — readxl, column names,
  missing values and types, cell ranges, writexl, worksheets,
  googlesheets4

- **Databases** (databases): Chapter 21 — DBI and duckdb, lazy dbplyr
  tables, show_query() and collect(), SQL clauses, NULL, joins

- **Arrow** (arrow): Chapter 22 — opening a CSV dataset with arrow,
  dplyr queries and collect(), parquet files and partitioning,
  performance, and to_duckdb()

- **Hierarchical Data** (hierarchical-data): Chapter 23 — lists,
  list-columns, unnest_longer() and unnest_wider(), names_sep,
  relational tables from nested data, JSON and jsonlite

- **Web Scraping** (web-scraping): Chapter 24 — scraping ethics, HTML
  elements and attributes, CSS selectors (tag, class, id, descendant),
  html_element and html_elements, text and attributes, building a tibble
  from a page

- **Functions** (functions): Chapter 25 — vector functions, summary
  functions, data frame functions, embracing and tidy evaluation,
  data-masking, plot functions, labeling with rlang::englue()

- **Iteration** (iteration): Chapter 26 — across() with .cols, .fns and
  .names, anonymous functions, if_any(), where(), list.files(), map()
  and list_rbind(), data in the file name, group_nest(), walk2() with
  write_csv() and ggsave()

- **A Field Guide to Base R** (base-r): Chapter 27 — subsetting with \[,
  \[\[ and \$, tibbles versus data frames, sapply(), vapply(), tapply(),
  for loops, base plots

- **Quarto** (quarto): Chapter 28 — chunk labels, include and message
  options, inline code and format(), figure captions, cross-references
  and sizing, knitr::kable() tables and table captions, duplicated chunk
  labels, embed-resources, parameters and quarto render -P

- **Quarto Formats** (quarto-formats): Chapter 29 — output options,
  multiple formats, revealjs slides, htmlwidgets (leaflet, DT), Shiny
  and websites

## Running Tutorials

To run a tutorial, use:
`learnr2::run_tutorial(name = "tutorial_name", package = "wickham.r4ds")`

## See also

Useful links:

- <https://learnr2-tutorials.github.io/wickham.r4ds/>

- <https://github.com/learnr2-tutorials/wickham.r4ds>

- Report bugs at
  <https://github.com/learnr2-tutorials/wickham.r4ds/issues>

## Author

**Maintainer**: David Kane <dave.kane@gmail.com>
([ORCID](https://orcid.org/0000-0002-6660-3934)) \[copyright holder\]
