# R for Data Science Tutorials

Package website: <https://learnr2-tutorials.github.io/wickham.r4ds/>

## About this package

**wickham.r4ds** is a collection of tutorials, one per chapter,
accompanying [*R for Data Science*](https://r4ds.hadley.nz) (2nd
edition) by Hadley Wickham, Mine Çetinkaya-Rundel, and Garrett
Grolemund. Students work through each chapter’s ideas in R, using AI to
build an analysis in their own Quarto document. Built with
**[learnr2](https://github.com/PPBDS/learnr2)**: each tutorial is a
Quarto document rendered to a static web page.

The tutorials use sentences and figures from the book, unaltered, under
its [CC BY-NC-ND 3.0 US
license](https://creativecommons.org/licenses/by-nc-nd/3.0/us/). That
material may not be used commercially or shared in altered form.
Everything else in the package is MIT licensed.

## Installation

Install the development version from [GitHub](https://github.com/) with:

``` r

remotes::install_github("learnr2-tutorials/wickham.r4ds", dependencies = TRUE)
```

This also installs **learnr2** from CRAN and every package the tutorials
use. Rendering a tutorial requires the [Quarto
CLI](https://quarto.org/docs/get-started/).

## Suggested paths

The [book’s
introduction](https://r4ds.hadley.nz/intro.html#how-this-book-is-organized)
explains its order: it starts with visualizing and transforming data
that is already tidy, and turns to importing and tidying later. There is
one tutorial per chapter, so the book’s parts are also paths through the
tutorials.

- **Everyone:** the *Whole game* tutorials, Chapters 1 to 8. Every later
  tutorial assumes them.
- **Then, in any order, the parts a course needs:** *Visualize*
  (Chapters 9 to 11), *Transform* (12 to 19), *Import* (20 to 24),
  *Program* (25 to 27), and *Communicate* (28 and 29). Within a part,
  take the tutorials in order.
- **Students who already know Quarto** may skip Chapters 28 and 29.

No tutorial relies on setup done in another.

## Tutorials

The recommended way to launch tutorials is with the [R Tutorials
extension for VS
Code](https://open-vsx.org/extension/PPBDS/vscode-r-tutorials), which
lists every installed tutorial and lets you start one with a click.

As a backup, you can launch a tutorial from the R console with
[`learnr2::run_tutorial()`](https://ppbds.github.io/learnr2/reference/run_tutorial.html),
providing the short name of the tutorial and the package name.

    learnr2::run_tutorial(name = "data-visualization",
                         package = "wickham.r4ds")

The tutorials are being written, one per chapter, in the book’s order.
Each is listed here when it is added.

- *Data Visualization* (“data-visualization”). Chapter 1: builds the
  chapter’s penguin scatterplot layer by layer with **ggplot2**, mapping
  flipper length, body mass, and species to position, color, and shape;
  then plots distributions and relationships to find that Biscoe
  Island’s penguins are heavier only because the Gentoo, the heaviest
  species, live there and nowhere else.
- *Workflow: Basics* (“workflow-basics”). Chapter 2: arithmetic,
  objects, vectors, comments that explain why, object names and the
  errors a typo causes, and calling functions with and without argument
  names. The first topic computes each penguin’s bill length divided by
  its depth and finds three humps, one per species; the second shows
  that longer bills look shallower across all penguins but are deeper
  within every species.
- *Data Transformation* (“data-transformation”). Chapter 3: dplyr’s
  verbs for rows, columns, and groups, joined into pipelines. The first
  topic finds the fastest flights out of New York City in 2013 and finds
  that one recorded air time must be wrong; the second summarizes
  flights by month and by day, then shows that the best career batting
  averages belong to players who barely batted.
- *Workflow: Code Style* (“workflow-code-style”). Chapter 4: the
  tidyverse style guide’s rules for names, spaces, pipes, and
  **ggplot2** code, and the **styler** package, practiced on `flights`.
  The first topic finds that the planes with the most extreme average
  delays are the ones that flew the fewest flights; the second finds
  that average speed rises with distance and then levels off, with
  Caribbean flights faster than California flights.
- *Data Tidying* (“data-tidying”). Chapter 5: what makes a dataset tidy,
  and pivoting longer and wider with **tidyr**. The Billboard chart,
  made longer, shows that songs ranked below 50 leave after exactly 20
  weeks; the WHO tuberculosis counts, made longer and then wider, show
  that each method of diagnosis was counted in different years and that
  reporting countries jump from 4 to 134 in 1995.
- *Workflow: Scripts and Projects* (“workflow-scripts-projects”).
  Chapter 6: `analysis.qmd` as the script that records your work and the
  R Terminal as a separate R session, finding that the days of the
  February 2013 blizzard cancelled half their flights instead of
  delaying them; then keeping data and figures in the repo with relative
  paths, ending in a plot of the prices of 53,940 diamonds.
- *Data Import* (“data-import”). Chapter 7: reading a CSV file with
  readr, then fixing the missing values, column names and column types
  it gets wrong (`N/A`, non-syntactic names, an age typed as “five”),
  ending in a plot of six students’ ages; then stacking three monthly
  sales files into one data frame, and finding that a CSV file forgets
  the column types you set while an RDS file keeps them, ending in a
  plot of sales falling from January to March.
- *Workflow: Getting Help* (“workflow-getting-help”). Chapter 8:
  searching Google and Stack Overflow for an error message, reading a
  help page, and making a reprex with the reprex package. A bar chart
  that fails with a `stat_count()` error, once fixed, shows departure
  delays building through the day; a reprex explains why
  `filter(dep_time == NA)` finds no cancelled flights, and the corrected
  count shows cancellations peaking at 472 during the February 8, 2013
  blizzard.
- *Layers* (“layers”). Chapter 9: aesthetic mappings, geoms, facets,
  stats, position adjustments and coordinate systems. The first topic
  layers plots of the `mpg` cars to find that the only big-engine cars
  with high highway mileage are five Corvette two-seaters; the second
  uses stats and positions on `diamonds` to find that the best-cut
  diamonds are the cheapest because they are the smallest.
- *Exploratory Data Analysis* (“exploratory-data-analysis”). Chapter 10:
  variation and covariation, explored in the prices and sizes of 53,940
  diamonds. The first topic finds diamonds 0 mm and 59 mm wide and sets
  them to missing, ending on a plot showing that a round diamond is
  about as wide as it is long; the second finds that Fair diamonds cost
  more than Ideal ones, then uses a model of price on carat to show
  that, for their weight, better-cut diamonds cost more.
- *Communication* (“communication”). Chapter 11: labels, annotations,
  scales, themes and patchwork layouts that turn exploratory plots into
  graphics for others. The first topic labels and annotates fuel economy
  against engine size and finds the Corvettes and diesel Volkswagens
  that beat the trend; the second rescales and combines plots of 53,940
  diamonds to show that Ideal-cut diamonds have the lowest median price
  because they are the smallest.
- *Logical Vectors* (“logical-vectors”). Chapter 12: comparisons,
  Boolean algebra, logical summaries, and conditional transformations
  with `if_else()` and `case_when()`, applied to `flights`. The first
  topic finds that the flights with no arrival delay are a mix of 8,255
  cancelled flights and 1,175 that left New York and were probably
  diverted; the second sorts every flight into cancelled, diverted, late
  or on time and finds that Virgin America and Delta got 81% of their
  flights in on time, against less than 65% for AirTran and ExpressJet.
- *Numbers* (“numbers”). Chapter 13: counting, transforming and
  summarizing the numbers in nycflights13, from weighted counts,
  recycling and modular arithmetic to ranks, quantiles and spread. The
  first topic finds that cancellations climb through the day to 4% of
  flights at 7 p.m.; the second, that on every day of 2013 the median
  delay sat below the mean.
- *Strings* (“strings”). Chapter 14: building strings from data with
  stringr and separating them again with tidyr, which shows that Mary
  led the girls’ names for 76 years and John and Michael the boys’ for
  44 each; then the letters inside a string, encodings and locales,
  which show that the share of boys whose names end in n rose from about
  14% before 1960 to 36% in 2011.
- *Regular Expressions* (“regular-expressions”). Chapter 15: how regular
  expressions describe patterns with literal characters, metacharacters,
  character classes, alternation, quantifiers, anchors and groups, and
  how stringr uses them to detect, count and extract text in baby names.
  The first topic finds that counting babies rather than names shows a
  sixfold rise in x names from 1980 to 2000, mostly the Alex family; the
  second, that girls’ names ending in ley boomed twice: in the 1930s
  through Shirley alone, and since the 1980s through hundreds of names
  spelled ley, lee and leigh.
- *Factors* (“factors”). Chapter 16: how forcats changes the order and
  the values of a factor’s levels, using the General Social Survey. The
  first topic orders religions by TV watching and finds that the most
  extreme averages come from the smallest groups, one pushed up by a
  single 24-hour answer; the second recodes and collapses party
  affiliation, then plots each party’s share by year to show
  Independents as the largest group and Republicans falling from 29% in
  2004 to 21% in 2014.
- *Dates and Times* (“dates-and-times”). Chapter 17: building date-times
  from the separate columns `flights` stores them in, pulling out
  components such as the day of the week and the minute of the hour,
  adding periods to fix overnight flights, and forcing time zones. The
  first topic finds that Saturdays had the fewest flights; the second,
  that Phoenix’s clock-based flight times jump by an hour on the days
  daylight saving time starts and ends, because Arizona does not use it.
- *Missing Values* (“missing-values”). Chapter 18: filling in, replacing
  and revealing missing values with tidyr and dplyr: values recorded as
  `NA`, rows that are simply absent, and groups with no observations.
  The first topic makes the absent destination-month rows of `flights`
  explicit, showing that the ski airports got flights only in winter and
  Nantucket and Martha’s Vineyard only in summer; the second uses
  anti-joins and empty factor levels to find that five of the 16
  carriers flew from only one of New York City’s three airports, and
  three more from only two.
- *Joins* (“joins”). Chapter 19: keys, mutating and filtering joins, and
  non-equi joins with dplyr. The first topic checks the keys of
  nycflights13’s five tables and finds that almost all of Envoy Air’s
  flights and most of American Airlines’ have no record in `planes`,
  because those airlines report fleet numbers; the second uses cross,
  inequality, rolling and overlap joins to give each of 100 employees a
  quarterly birthday party, including two born before the first party.
- *Spreadsheets* (“spreadsheets”). Chapter 20: reading Excel files with
  readxl, fixing names, missing values and types, writing with writexl,
  and reading only the data cells of a sheet with notes around it,
  ending on a timeline of ten famous people in the arts who died in 2016
  or early 2017; then the chapter’s penguins Google Sheet, read from a
  saved copy with the googlesheets4 code shown alongside, whose three
  island worksheets, stacked, show that in every species the median male
  is 400 to 800 g heavier than the median female.
- *Databases* (“databases”). Chapter 21: connecting to an in-process
  duckdb database with DBI, then querying it with SQL and with dplyr
  code that dbplyr translates to SQL. The first topic summarizes diamond
  prices inside the database and finds that above 2 carats the median
  price stops rising, under a ceiling of \$18,823; the second reads the
  SQL behind each dplyr verb, joins `flights` to `planes`, and finds 410
  flights “flown” by helicopters at 426 mph, because some tail numbers
  matched the wrong aircraft.
- *Arrow* (“arrow”). Chapter 22: opening a CSV file with arrow without
  loading it, querying it with dplyr, and rewriting it as parquet files
  partitioned by year, using a 3,000-row random sample of the book’s
  41-million-row file of Seattle Public Library checkouts. The first
  topic finds that one bestseller, 579 checkouts of *We Were Eight Years
  in Power*, makes 2017 look like a boom year in the sample, so it
  counts titles borrowed instead and finds that they fell by a third in
  2020; the second finds that no printed book in the sample was borrowed
  from April to July 2020, and that ebook checkouts passed printed book
  checkouts in 2020 and 2021.
- *Hierarchical Data* (“hierarchical-data”). Chapter 23: lists and
  list-columns, and how unnesting turns them into rows and columns. The
  first topic rectangles the GitHub repositories in `gh_repos` and finds
  that it stops at 30 repositories per user, so it holds only 176 of its
  six users’ 443; the second builds tables of Game of Thrones
  characters, titles and books from `got_chars`, reads the JSON it came
  from, and shows that the fifth book has twice as many point-of-view
  characters as the first.
- *Web Scraping* (“web-scraping”). Chapter 24: reading saved web pages
  with **rvest**, finding elements with CSS selectors, and pulling out
  their text and attributes. The first topic takes apart the home page
  of rvest’s website and finds that 198 of its 200 `<span>` elements
  exist only to color its code; the second scrapes rvest’s Star Wars
  page into a tibble and finds that the films came out of order,
  Episodes 4 to 6 first and Episodes 1 to 3 sixteen years later.
- *Functions* (“functions”). Chapter 25: vector, data frame and plot
  functions, and embracing with `{{ }}`. The first topic writes a
  rescaling function and finds that one impossible 1,048 mph wind speed
  at Newark squeezes every other rescaled value below 0.041, and with it
  removed, that March is the windiest month and August the calmest; the
  second wraps dplyr verbs and ggplot2 plots in functions to find Jabba
  the Hutt, whose 1,358 kg hides the link between height and mass
  (correlation 0.13 with him, 0.75 without).
- *Iteration* (“iteration”). Chapter 26: doing the same thing to many
  columns with `across()` and to many files with **purrr**’s `map()`,
  `list_rbind()` and `walk2()`. The first topic summarizes all of the
  penguin measurements at once and finds that males are larger than
  females in every measurement of every species, most of all in body
  mass (12% to 20% heavier); the second reads the 12 yearly gapminder
  spreadsheets into one data frame, writes a CSV file and a plot for
  each continent, and shows that Africa’s median life expectancy stopped
  rising after 1987, when 18 of its 52 countries began a decline.
- *A Field Guide to Base R* (“base-r”). Chapter 27: selecting with `[`,
  `[[` and `$`, the apply family, `for` loops and base R’s
  [`plot()`](https://rdrr.io/r/graphics/plot.default.html) and
  [`hist()`](https://rdrr.io/r/graphics/hist.html), all on `diamonds`.
  The first topic finds that big diamonds have low clarity: the two
  lowest clarities make up 6% of diamonds under 0.5 carats but 39 of the
  40 of 3 carats or more; the second finds that price per carat jumps at
  round weights, rising 33% from just under 0.5 carats to just over it
  and 16% at 1 carat.
- *Quarto* (“quarto”). Chapter 28: what the chapter adds to the Quarto
  students already use: chunk labels and options, inline code, figure
  captions, cross-references and sizes, formatted tables,
  duplicated-label errors, self-contained pages, and parameters. The
  first topic rebuilds the chapter’s diamond-sizes report and finds that
  diamond weights pile up at and just above each tenth of a carat, with
  47% ending in 0 or 1 hundredths against 3.5% ending in 9. The second
  turns the fuel-economy example into a parameterized report, rendered
  for SUVs and then pickups, and finds that the six 2.5-liter SUVs, all
  Subarus, get the best highway mileage.
- *Quarto Formats* (“quarto-formats”). Chapter 29: output formats and
  their options in the YAML header, one document rendered as HTML and
  GitHub Flavored Markdown, the same document rendered as revealjs
  slides, and interactive leaflet maps and DT tables. The first topic
  maps the 5,307 heights of R’s `volcano` grid and finds that
  Maungawhau’s 195 m summit sits on the rim of a crater; the second
  takes slices through the grid and finds the crater floor, 148 m high,
  47 m below the summit.
