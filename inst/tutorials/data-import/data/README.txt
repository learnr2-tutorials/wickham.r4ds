students.csv
01-sales.csv
02-sales.csv
03-sales.csv

The four data files of Chapter 7, "Data import", of R for Data Science (2nd
edition) by Hadley Wickham, Mine Cetinkaya-Rundel, and Garrett Grolemund,
https://r4ds.hadley.nz/data-import.html. The chapter links them as
https://pos.it/r4ds-students-csv, https://pos.it/r4ds-01-sales,
https://pos.it/r4ds-02-sales, and https://pos.it/r4ds-03-sales, which
redirect to data/students.csv, data/01-sales.csv, data/02-sales.csv, and
data/03-sales.csv in the book's repo, https://github.com/hadley/r4ds (main
branch). The files here are byte-for-byte copies of those, checked against
the pos.it downloads in December 2026.

students.csv: six students, one row each, with columns Student ID, Full
Name, favourite.food, mealPlan, and AGE. It holds the problems the chapter
fixes: a missing food written as N/A, an age typed as "five", and column
names with spaces and in several styles. Leon Rossini's AGE is empty. The
file begins with a UTF-8 byte order mark and has no final newline.

01-sales.csv, 02-sales.csv, 03-sales.csv: units sold (n) of each item of
two brands in January, February, and March 2019, with columns month, year,
brand, item, and n; 7, 6, and 6 rows. 01-sales.csv has no final newline.
The book does not say what the brands or items are: the files illustrate
data split across several files.
