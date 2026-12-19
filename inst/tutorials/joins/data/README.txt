employees.csv

The 100 employees of the rolling-join and overlap-join examples in Chapter 19,
"Joins", of R for Data Science (2nd edition) by Hadley Wickham, Mine
Cetinkaya-Rundel, and Garrett Grolemund, https://r4ds.hadley.nz/joins.html.
The chapter makes them at random, with names from the babynames package and
birthdays in 2022, and does not save them to a file. This file holds the
result of the chapter's own code, run with R 4.5 and babynames 1.0.1 in
December 2026:

  set.seed(123)
  employees <- tibble(
    name = sample(babynames::babynames$name, 100),
    birthday = ymd("2022-01-01") + (sample(365, 100, replace = TRUE) - 1)
  )
  write_csv(employees, "data/employees.csv")

Columns: name (a first name from babynames, which lists the names on US
Social Security card applications) and birthday (a date in 2022, as
YYYY-MM-DD). 100 rows, one per employee. The names are all different, the
birthdays are not: 88 distinct dates, from 2022-01-04 to 2022-12-31.
