The two spreadsheets of Chapter 20, "Spreadsheets", of R for Data Science (2nd
edition) by Hadley Wickham, Mine Cetinkaya-Rundel, and Garrett Grolemund,
https://r4ds.hadley.nz/spreadsheets.html.

Both files are byte-for-byte copies of data/students.xlsx and
data/penguins.xlsx in the book's repo, https://github.com/hadley/r4ds (main
branch, commit a295fa5), copied in December 2026. The chapter's Excel section
reads these files. Its Google Sheets section reads the same data from two
public Google Sheets, which the chapter says can be downloaded as these Excel
files:

  students  https://docs.google.com/spreadsheets/d/1V1nPp1tzOuutXFLb3G9Eyxi3qxeEhnOXUzL5_BcCQ0w/
  penguins  https://docs.google.com/spreadsheets/d/1aFu8lnD_g0yjF5O-K6SFgSEWiHPpgvFCF0NY9D6LXnY/

The tutorial must render with no network and no Google sign-in, so students
read these copies with readxl, and the tutorial shows the googlesheets4 calls
(sheet_names(), read_sheet()) only as displayed code. Checked in December
2026 with googlesheets4 1.1.2 after gs4_deauth(): read_sheet() on the
penguins sheet's "Torgersen Island" worksheet returns 52 rows, with the four
measurement columns as list-columns, and sheet_names() returns "Torgersen
Island", "Biscoe Island", "Dream Island". A fresh download of the penguins
Google Sheet as .xlsx (File > Download, or .../export?format=xlsx) holds the
same values as penguins.xlsx, but stores the numbers in the columns that
also hold the text NA with a different format, so read as text they print as
"181.0" rather than "181" or "40.299999999999997". The tutorial's knowledge
drops quote the book's copy.

students.xlsx: one worksheet, six students, with columns Student ID, Full
Name, favourite.food, mealPlan, and AGE. A missing food is written N/A, one
age is the word "five", and Leon Rossini's AGE cell is empty.

penguins.xlsx: the 344 penguins of the palmerpenguins package, in three
worksheets, one per island: Torgersen Island (52 rows), Biscoe Island (168),
and Dream Island (124), each with columns species, island, bill_length_mm,
bill_depth_mm, flipper_length_mm, body_mass_g, sex, and year. Missing values
are the text NA. Read with na = "NA" and stacked, the data equal
palmerpenguins::penguins.

The tutorial's third spreadsheet, deaths.xlsx, ships with the readxl package
and is found with readxl_example("deaths.xlsx"), so it is not copied here.
