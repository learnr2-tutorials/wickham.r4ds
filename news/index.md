# Changelog

## wickham.r4ds (development version)

- Every tutorial now has voice questions, three in most. Exercises after
  each one are renumbered, so answers saved in a browser under the old
  numbers no longer line up.

- Prompts state the goal in plain words, without function names, column
  names, or rounding instructions. Knowledge drops are at most two
  sentences.

- Added the tutorial for Chapter 22, *Arrow* (`arrow`), which works with
  a 3,000-row random sample of the book’s 9 GB file of Seattle library
  checkouts, shipped in its `data/`.

- Added the tutorial for Chapter 28, *Quarto* (`quarto`), with the
  book’s Quarto workflow diagram.

- Added the tutorial for Chapter 29, *Quarto Formats*
  (`quarto-formats`), with the book’s Shiny figure.

- Added the tutorial for Chapter 27, *A Field Guide to Base R*
  (`base-r`).

- Added the tutorial for Chapter 26, *Iteration* (`iteration`), which
  ships the chapter’s 12 gapminder spreadsheets in its `data/`.

- Added the tutorial for Chapter 25, *Functions* (`functions`).

- Added the tutorial for Chapter 24, *Web Scraping* (`web-scraping`),
  which reads saved copies of two rvest web pages from its `data/`, so
  it renders with no network. `.gitignore` and `.Rbuildignore` now let a
  tutorial’s `data/*.html` through.

- Added the tutorial for Chapter 21, *Databases* (`databases`), which
  builds an in-memory duckdb database at render.

- Added the tutorial for Chapter 18, *Missing Values*
  (`missing-values`).

- Added the tutorial for Chapter 20, *Spreadsheets* (`spreadsheets`),
  with the book’s `students.xlsx` and `penguins.xlsx` in its `data/`.

- Added the tutorial for Chapter 23, *Hierarchical Data*
  (`hierarchical- data`), which rectangles `gh_repos`, `gh_users` and
  `got_chars` from **repurrrsive** and reads JSON with **jsonlite**.

- Added the tutorial for Chapter 19, *Joins* (`joins`), with the
  chapter’s 100 simulated employees in its `data/`.

- Added the tutorial for Chapter 17, *Dates and Times*
  (`dates-and-times`).

- Added the tutorial for Chapter 15, *Regular Expressions*
  (`regular- expressions`).

- Added the tutorial for Chapter 16, *Factors* (`factors`).

- Added the tutorial for Chapter 12, *Logical Vectors*
  (`logical-vectors`): the flights that never arrived, and each
  airline’s on-time record.

- Added the tutorial for Chapter 14, *Strings* (`strings`), which builds
  and separates strings from the babynames data and follows the rise of
  boys’ names ending in n.

- Added the tutorial for Chapter 13, *Numbers* (`numbers`).

- Added the tutorial for Chapter 11, *Communication* (`communication`).

- Added the tutorial for Chapter 6, *Workflow: Scripts and Projects*
  (`workflow-scripts-projects`). The package tests now accept a `data/`
  file that a tutorial’s own code writes at render, so a file the
  student makes is not shipped.

- Added the tutorial for Chapter 8, *Workflow: Getting Help*
  (`workflow- getting-help`).

- Added the tutorial for Chapter 10, *Exploratory Data Analysis*
  (`exploratory-data-analysis`).

- Added the tutorial for Chapter 9, *Layers* (`layers`).

- Added the tutorial for Chapter 7, *Data Import* (`data-import`), with
  the chapter’s four CSV files in its `data/`.

- Added the tutorial for Chapter 4, *Workflow: Code Style*
  (`workflow-code- style`).

- Added the tutorial for Chapter 2, *Workflow: Basics*
  (`workflow-basics`). DESCRIPTION now requires ggthemes 8.0.0 or later.

- Added the tutorial for Chapter 5, *Data Tidying* (`data-tidying`),
  with the Billboard top 100 of 2000 and the WHO tuberculosis counts.

- Added the tutorial for Chapter 3, *Data Transformation*
  (`data- transformation`).

- Added the tutorial for Chapter 1, *Data Visualization*
  (`data- visualization`), the package’s reference tutorial.

- First version: the package, its tests, and its project guide, with one
  tutorial planned for each chapter of *R for Data Science*.
