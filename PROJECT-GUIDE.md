# Project guide: wickham.r4ds

`wickham.r4ds` is a learnr2 tutorial package with one tutorial per
chapter of *R for Data Science* (2nd edition), covering how to import,
tidy, transform, visualize, and communicate data with the tidyverse.

## Read first: making-tutorials

The rules for every tutorial live in
**[learnr2-tutorials/making-tutorials](https://github.com/learnr2-tutorials/making-tutorials)**
(locally:
[`../making-tutorials/`](https://learnr2-tutorials.github.io/making-tutorials/)):
its
[guide](https://github.com/learnr2-tutorials/making-tutorials/blob/main/guide.md)
and [style
rules](https://github.com/learnr2-tutorials/making-tutorials/blob/main/style.md).
Read them first. They are the default wherever this file is silent.

This file is the package’s `PROJECT-GUIDE.md`, which the guide requires
of every collection (§1, *The project guide*). It says only what is
specific to this package: its source, what the guide leaves to the
project, and the departures. `CLAUDE.md` only imports it. Both are
build-ignored. When a lesson learned here applies to every collection,
fix it in making-tutorials, not here.

## The source

**[*R for Data Science*](https://r4ds.hadley.nz)** (2nd edition) by
Hadley Wickham, Mine Çetinkaya-Rundel, and Garrett Grolemund. Its source
is [hadley/r4ds](https://github.com/hadley/r4ds): one Quarto file per
chapter (`data-visualize.qmd`), written one sentence per line, with
hand-made diagrams in `diagrams/` and screenshots in `screenshots/` and
`images/`. Work from the `.qmd`, so that copied sentences are exact.

**License: [CC BY-NC-ND 3.0
US](https://creativecommons.org/licenses/by-nc-nd/3.0/us/)**, on the
book’s website and in its repo’s `LICENSE`. The guide’s *unaltered or
not at all* rules apply (§7, *The source’s license*), with its NC-ND
acknowledgment, naming CC BY-NC-ND 3.0 US. Check every tutorial with
`python3 tools/verbatim.py <tutorial.qmd> <chapter.qmd>`: a sentence you
meant to copy that comes back `OURS` has been altered. Leave out any
figure the book credits to someone else, such as artwork by Allison
Horst.

Each chapter’s tutorial:

| \# | Directory | Chapter | Source file |
|----|----|----|----|
| 1 | `data-visualization` | [Data Visualization](https://r4ds.hadley.nz/data-visualize.html) | `data-visualize.qmd` |
| 2 | `workflow-basics` | [Workflow: Basics](https://r4ds.hadley.nz/workflow-basics.html) | `workflow-basics.qmd` |
| 3 | `data-transformation` | [Data Transformation](https://r4ds.hadley.nz/data-transform.html) | `data-transform.qmd` |
| 4 | `workflow-code-style` | [Workflow: Code Style](https://r4ds.hadley.nz/workflow-style.html) | `workflow-style.qmd` |
| 5 | `data-tidying` | [Data Tidying](https://r4ds.hadley.nz/data-tidy.html) | `data-tidy.qmd` |
| 6 | `workflow-scripts-projects` | [Workflow: Scripts and Projects](https://r4ds.hadley.nz/workflow-scripts.html) | `workflow-scripts.qmd` |
| 7 | `data-import` | [Data Import](https://r4ds.hadley.nz/data-import.html) | `data-import.qmd` |
| 8 | `workflow-getting-help` | [Workflow: Getting Help](https://r4ds.hadley.nz/workflow-help.html) | `workflow-help.qmd` |
| 9 | `layers` | [Layers](https://r4ds.hadley.nz/layers.html) | `layers.qmd` |
| 10 | `exploratory-data-analysis` | [Exploratory Data Analysis](https://r4ds.hadley.nz/EDA.html) | `EDA.qmd` |
| 11 | `communication` | [Communication](https://r4ds.hadley.nz/communication.html) | `communication.qmd` |
| 12 | `logical-vectors` | [Logical Vectors](https://r4ds.hadley.nz/logicals.html) | `logicals.qmd` |
| 13 | `numbers` | [Numbers](https://r4ds.hadley.nz/numbers.html) | `numbers.qmd` |
| 14 | `strings` | [Strings](https://r4ds.hadley.nz/strings.html) | `strings.qmd` |
| 15 | `regular-expressions` | [Regular Expressions](https://r4ds.hadley.nz/regexps.html) | `regexps.qmd` |
| 16 | `factors` | [Factors](https://r4ds.hadley.nz/factors.html) | `factors.qmd` |
| 17 | `dates-and-times` | [Dates and Times](https://r4ds.hadley.nz/datetimes.html) | `datetimes.qmd` |
| 18 | `missing-values` | [Missing Values](https://r4ds.hadley.nz/missing-values.html) | `missing-values.qmd` |
| 19 | `joins` | [Joins](https://r4ds.hadley.nz/joins.html) | `joins.qmd` |
| 20 | `spreadsheets` | [Spreadsheets](https://r4ds.hadley.nz/spreadsheets.html) | `spreadsheets.qmd` |
| 21 | `databases` | [Databases](https://r4ds.hadley.nz/databases.html) | `databases.qmd` |
| 22 | `arrow` | [Arrow](https://r4ds.hadley.nz/arrow.html) | `arrow.qmd` |
| 23 | `hierarchical-data` | [Hierarchical Data](https://r4ds.hadley.nz/rectangling.html) | `rectangling.qmd` |
| 24 | `web-scraping` | [Web Scraping](https://r4ds.hadley.nz/webscraping.html) | `webscraping.qmd` |
| 25 | `functions` | [Functions](https://r4ds.hadley.nz/functions.html) | `functions.qmd` |
| 26 | `iteration` | [Iteration](https://r4ds.hadley.nz/iteration.html) | `iteration.qmd` |
| 27 | `base-r` | [A Field Guide to Base R](https://r4ds.hadley.nz/base-R.html) | `base-R.qmd` |
| 28 | `quarto` | [Quarto](https://r4ds.hadley.nz/quarto.html) | `quarto.qmd` |
| 29 | `quarto-formats` | [Quarto Formats](https://r4ds.hadley.nz/quarto-formats.html) | `quarto-formats.qmd` |

## What this package sets

- **Reference tutorial:** `inst/tutorials/data-visualization/`. Copy its
  patterns.
- **Patterns the reference tutorial set.**
  - **Package names in copied sentences.** Our own prose bolds and links
    a package on its first mention. A copied book sentence keeps the
    book’s formatting, even an unbolded “ggplot2”, since the license
    forbids changing it.
  - **Warnings and messages.** The student first sees a warning (such as
    “Removed 2 rows”), then finds its cause, then hides it with
    `#| warning: false`. Once a student has added a chunk option, our
    answers carry it too.
  - **Final plots** use `theme_minimal()`, Title Case titles, axis
    labels in the form “Flipper length (mm)”, and a caption naming the
    data’s source, such as “Source: palmerpenguins package, Palmer
    Station LTER, 2007-2009”.
  - **Help pages** are called with the package name
    ([`?palmerpenguins::penguins`](https://allisonhorst.github.io/palmerpenguins/reference/penguins.html)).
    R 4.5 and later has its own
    [`datasets::penguins`](https://rdrr.io/r/datasets/penguins.html),
    with different column names, so the bare call is ambiguous.
  - **Sentences to leave out:** any whose source has inline R
    (`` `r nrow(penguins)` ``), a cross-reference, RStudio, or a quoted
    warning or message that the current package version words
    differently.
- **Light tools before the chapter that teaches them.** A tutorial may
  ask the AI for something a later chapter teaches, such as a
  [`filter()`](https://rdrr.io/r/stats/filter.html) or a `count()` in
  Chapter 1, when the idea is this chapter’s (missing values, counts)
  and the student only checks the result.
- **Students arrive** having done `vscode.tutorials` through its Quarto
  tutorial. They have not used the tidyverse: this book teaches it. Ask
  only about what this chapter or an earlier one has taught.
- **RStudio.** The book assumes RStudio. Our students use VS Code (guide
  §1). A book sentence that names RStudio, its panes, or its keyboard
  shortcuts cannot be adapted, so leave it out.
- **The Workflow chapters** (2, 4, 6, and 8) are short and use little
  data. Their tutorials still have two topics, and may analyze a dataset
  from the chapter just before, which the student already knows. Record
  that in *Departures* the first time a tutorial does it.
- **Chapters 28 and 29, on Quarto,** teach a skill students already have
  (guide §1, *Assumed skills*). Their tutorials go further than the
  assumed skills, into what the chapters add: cross-references,
  parameters, figure options, and output formats.
- **ggthemes 8.0.0 or later** (DESCRIPTION requires it). Write
  `scale_color_colorblind()`: the British spelling is deprecated.
- **Data** comes from the R packages the book uses: **palmerpenguins**,
  **ggthemes**, **nycflights13**, **babynames**, **gapminder**,
  **tidyverse**’s own datasets (`diamonds`, `mpg`, `table1`), and
  others. A file the book reads from a URL is copied into the tutorial’s
  `data/` and downloaded from there.
- **Models are base R.** Where the book fits a model with tidymodels
  (Chapter 10’s `linear_reg() |> fit()` and `augment()`), the tutorial
  uses [`lm()`](https://rdrr.io/r/stats/lm.html) inside the pipe, such
  as `mutate(resid = exp(residuals(lm(log(price) ~ log(carat)))))`, and
  the Summary names what the book uses. tidymodels is not in Suggests.
- **An error that is the lesson** follows the reference tutorial’s arc
  for warnings: the student sees the error, keeps the page rendering
  with `#| error: true`, and removes that option once the code works
  (strings).
- **Embracing braces in prose.** Inline code that starts with `{{` loses
  a brace to Quarto’s filter, so prose writes `{{{ var }}}` to show
  `{{ var }}`, as the book’s source does. Code blocks and chunks keep
  plain `{{ var }}` (functions).
- **A file the student writes is not shipped.** When a chapter has
  students save a file (`write_csv()`, `ggsave()`), our answer chunks
  never write into the tutorial’s folder at render, except as below; the
  evidence is an `ls` listing. If later answer chunks read that file, a
  hidden chunk (`#| include: false`) writes it before them and another
  removes it at the end, and the tests accept a `data/` path that the
  tutorial’s own code writes. The package does not ship a copy.
- **Chapters that need the network.** Arrow (22) works with a 9 GB file,
  Spreadsheets
  20. reads Google Sheets, and Web Scraping (24) reads live web pages.
      Their tutorials must render with no network and run fast: save a
      small extract, a sheet’s contents, or a page’s HTML in `data/`,
      record in `data/README.txt` how it was made, and have the student
      read that copy. Show the book’s own request in a knowledge drop or
      as displayed code. A saved web page is an `.html` file, which the
      package otherwise ignores as a rendered tutorial: `.gitignore`
      re-includes `inst/tutorials/*/data/*.html`, and `.Rbuildignore`
      ignores only `.html` files directly in a tutorial’s folder
      (web-scraping). Ship only pages whose license allows it, and
      record it in `inst/COPYRIGHTS`.
- **Voice questions:** every tutorial has three
  (`allow_audio = TRUE, allow_text = FALSE, max_seconds = 45`), usually
  one after each topic’s finished plot and one on a recent knowledge
  drop. The Introduction tells students to open the tutorial in Chrome
  or Edge.

## Departures from the guide

Each entry names the rule, says what this package does instead, and why.
Mark a known gap that is not yet fixed *not yet done*.

- **A Workflow chapter’s tutorial analyzes the previous chapter’s data**
  (guide §7, *Its data*). `workflow-basics` uses `penguins` from Chapter
  1, since Chapter 2 has no dataset of its own. The project guide’s rule
  on Workflow chapters allows this.
- **Named intermediate objects in `workflow-code-style`** (style rules
  §4, one pipe over intermediate variables). Chapter 4 teaches naming a
  result after summarizing and breaking up long pipes, so `plane_delays`
  and `dest_speeds` are named.
- **An R Terminal command beyond `show_file()` in
  `workflow-code-style`** (guide §2). Students run
  `styler::style_file("analysis.qmd")`, since **styler** is the
  chapter’s tool. It is in `Suggests` for that reason, though no chunk
  of ours calls it.
- **Our own alt text for a book figure, when the book’s does not stand
  alone** (guide §6, *Alt text*, which keeps the book’s). The book’s alt
  text often refers to its surrounding text, such as “following the
  steps outlined above”, which the tutorial does not show, and the
  license forbids adapting it. Then we write our own. Alt text that
  stands alone is copied exactly, as the guide asks (layers).
- **A dataset the chapter does not use, in `quarto-formats`** (guide §7,
  *Its data*). Chapter 29 has no dataset of its own. The tutorial uses
  base R’s `volcano`, the heights of Maungawhau, the mountain in the
  chapter’s leaflet map, rather than a fifth tutorial on `diamonds`.
- **Formats that need other software are explained, not rendered**
  (`quarto-formats`). PDF and Word appear only in knowledge drops; `gfm`
  and revealjs are rendered from the R Terminal. Websites are taught
  only in knowledge drops, since publishing one is an assumed skill
  (guide §1).
- **Figure size is taught with `fig-asp` and `out-width`** (`quarto`).
  The tests forbid `#| fig-width:` and `#| fig-height:` in answer
  chunks, so the book’s document-level `fig-width` advice appears only
  in a knowledge drop.
- **Data files are not line-ending converted** (`.gitattributes`). Git
  on Windows checks text files out with CRLF line endings, and rvest
  keeps the carriage returns, so on Windows the saved Star Wars page’s
  dates read as `"\r Released: 1999-05-19\r"` and fail to parse.
  `.gitattributes` marks every file under a tutorial’s `data/` as
  `-text`, so it ships exactly as committed.
