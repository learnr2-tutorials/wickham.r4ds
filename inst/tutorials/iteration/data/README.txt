1952.xlsx 1957.xlsx 1962.xlsx 1967.xlsx 1972.xlsx 1977.xlsx
1982.xlsx 1987.xlsx 1992.xlsx 1997.xlsx 2002.xlsx 2007.xlsx

The 12 Excel spreadsheets of Chapter 26, "Iteration", of R for Data Science
(2nd edition) by Hadley Wickham, Mine Cetinkaya-Rundel, and Garrett
Grolemund, https://r4ds.hadley.nz/iteration.html. The chapter reads them from
data/gapminder/ in the book's repo, https://github.com/hadley/r4ds (main
branch, https://github.com/hadley/r4ds/tree/main/data/gapminder). The files
here are byte-for-byte copies of those, taken at commit a295fa5 in December
2026. They sit directly in data/, with no gapminder/ folder, so that each
download URL names a file in this tutorial's own data/ directory.

Each file holds one year of the gapminder package's data
(https://github.com/jennybc/gapminder, by Jenny Bryan, from
https://www.gapminder.org): one sheet of 142 rows, one per country, with
columns country, continent, lifeExp (life expectancy at birth, in years),
pop (population), and gdpPercap (GDP per person, in inflation-adjusted US
dollars). The year is recorded only in the file name. Stacked, the 12 files
give the 1,704 rows of gapminder::gapminder.

Students write gapminder.csv, gapminder-<continent>.csv, and
life-expectancy-<continent>.png in their own repos. None of those is shipped
here, and the tutorial's own code never writes them.
