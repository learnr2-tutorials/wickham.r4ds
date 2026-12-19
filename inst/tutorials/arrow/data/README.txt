seattle-library-checkouts.csv

A random sample of 3,000 of the 41,389,465 rows of the file that Chapter 22,
"Arrow", of R for Data Science (2nd edition) by Hadley Wickham, Mine
Cetinkaya-Rundel, and Garrett Grolemund, https://r4ds.hadley.nz/arrow.html,
downloads:

  https://r4ds.s3.us-west-2.amazonaws.com/seattle-library-checkouts.csv

That file is 9,211,969,044 bytes (Last-Modified 4 December 2022). It is the
Seattle Public Library's "Checkouts by Title" dataset,
https://data.seattle.gov/Community/Checkouts-by-Title/tmmm-ytt6, from April
2005 to October 2022: one row for each title, usage class, and checkout type
in each month, with the number of checkouts. The tutorial cannot download 9 GB
at render, and students should not have to, so it ships this extract.

The extract has the same 12 columns, in the same order, as the book's file.
Its rows are byte-for-byte copies of the book's rows, in the book's file order,
with the book's header line. It is 660,866 bytes.

How the rows were chosen. The whole file was never downloaded. 3,000 byte
offsets were drawn at random (set.seed(2022)) from the file, and for each one
an 8 KB byte-range request returned the bytes that start there. The sampled
row is the first complete row after the offset. A row's chance of being
chosen is proportional to the length of the row before it, which has nothing
to do with its own contents, so the sample is, in effect, a simple random
sample of rows. No two offsets chose the same row. The sample was made on 19
December 2026 with R 4.5, readr, purrr, and curl, by the code below, run as
Rscript build-extract.R seattle-library-checkouts.csv.

What the sample can and cannot show. Checkouts per row are very skewed (the
median is 2, the largest is 579), so a year's total of checkouts in the
sample can swing with a single bestseller: one row, 579 checkouts of "We were
eight years in power" in November 2017, is 41% of the sample's 2017 total.
Counts of rows are much steadier. The tutorial teaches this.

The sample was checked against totals of the full dataset from the
data.seattle.gov API (December 2026), which has 41,389,465 rows from April
2005 to October 2022, the book's count. The sample gets right the facts the
tutorial uses: the data run from April 2005 to October 2022; the number of
rows per month fell by about a third from 2019 to 2020 (from 2,589,001 rows
in 2019 to 1,721,376 in 2020); printed book checkouts nearly stopped from
April to July 2020 (317,946 in February 2020, 70 in April); and ebook
checkouts passed printed book checkouts in 2020 and 2021 (2,793,961 against
1,241,999 in 2020, and 2,705,503 against 2,266,438 in 2021) but not in
January to October 2022 (2,265,598 against 2,431,502). In the sample, ISBN
is filled in only from May 2022.

The parquet files that the tutorial writes (data/seattle-library-checkouts/,
one folder per CheckoutYear) are made at render and removed afterwards. They
are not shipped.

------------------------------------------------------------------------------
build-extract.R
------------------------------------------------------------------------------
library(tidyverse)
library(curl)

url <- "https://r4ds.s3.us-west-2.amazonaws.com/seattle-library-checkouts.csv"
size <- 9211969044 # bytes, from the file's Content-Length
header <- "UsageClass,CheckoutType,MaterialType,CheckoutYear,CheckoutMonth,Checkouts,Title,ISBN,Creator,Subjects,Publisher,PublicationYear"

# 3,000 random byte offsets in the file, in file order.
set.seed(2022)
offsets <- sort(sample.int(size - 10000, 3000) + nchar(header))

# Fetch the 8 KB that start at each offset, retrying any failed request.
chunks <- vector("list", length(offsets))
fetch <- function(idx) {
  pool <- new_pool(total_con = 8, host_con = 8)
  for (i in idx) {
    local({
      j <- i
      h <- new_handle()
      handle_setheaders(h, Range = sprintf("bytes=%.0f-%.0f", offsets[j], offsets[j] + 8191))
      curl_fetch_multi(url, handle = h, pool = pool,
        done = function(res) if (res$status_code == 206) chunks[[j]] <<- res$content,
        fail = function(msg) NULL)
    })
  }
  multi_run(pool = pool)
}
while (any(map_lgl(chunks, is.null))) {
  invisible(fetch(which(map_lgl(chunks, is.null))))
}

# The sampled row is the first complete row after the offset: skip the
# partial line the offset falls in, then take lines until the quotes balance,
# since a quoted field may hold a line break. The bytes are kept exactly.
first_row <- function(chunk) {
  nl <- which(chunk == as.raw(10))
  start <- nl[1] + 1
  for (end in nl[-1]) {
    line <- chunk[start:(end - 1)]
    if (sum(line == as.raw(34)) %% 2 == 0) return(line)
  }
  stop("no complete row")
}
rows <- map(chunks, first_row)
stopifnot(!anyDuplicated(map_chr(rows, rawToChar)))

con <- file(commandArgs(TRUE)[1], "wb")
writeBin(charToRaw(paste0(header, "\n")), con)
for (row in rows) writeBin(c(row, as.raw(10)), con)
close(con)
