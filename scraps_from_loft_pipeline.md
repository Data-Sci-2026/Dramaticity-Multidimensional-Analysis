# Scraps from the Loft Pipeline
Zach Shultz
2026-12-08

## Prereqs

Note that the polite package was not available from CRAN when this
project was being created. If that is still the case, an older version
of the package can still be downloaded to utilize the polite features.

``` r
library(tidyverse)
library(rvest)
library(polite)
```

## Intro

This document is a place for the pipeline to create the Scraps from the
Loft data frame.

## Reading in the Data

The code below shows how to do this with `html` filling in for a link to
the page with the transcript. For the purposes of this document we can
look at the test page I used, the Adults Episode 4 transcript. Note that
the polite package has not been incorporated yet since this is only one
file. For loading multiple files, be sure to be polite (shown below)!

``` r
html <- "https://scrapsfromtheloft.com/tv-series/adults-s01e04-house-rules-transcript/"

#reads in the website
show <- read_html(html)
```

## Finding the right Elements and Transformation

Using selector gadget, I was able to find the correct elements I wanted
to target fairly quickly as shown in the code below.

``` r
show_script <- show |>
  #find all elements on the web page that are actually dialogue
  html_elements(".single-content p") |>
  #turn those elements into only text
  html_text2()

#turn our character vector into a df
show_df <- data.frame(show_script) 
```

I also transformed this into a data frame. While this probably wasn’t
strictly necessary, it made it easier to borrow code from the [Santa
Barbara Pipeline](santa_barbara_pipeline.qmd) which saved time and
energy. Note that the Santa Barbara Pipeline no longer cleans data
frames, but all of the code here still works properly.

## Cleaning the Data

The next step was to eliminate the first four lines. Luckily, in every
transcript the first four lines are dedicated to the same structure,
making it easy to leave only the text we want.

``` r
show_df <- show_df |>
  #removes the first four rows which are not actually dialogue from the show
  slice(-(1:4))
```

Below is the clean function we use to remove extraneous symbols and
words that are not part of the actual dialogue.

``` r
#defines a function for cleaning each string in our df
clean <- function(string) {
  string |>
    #remove a [ followed by any number of any characters and then a ]
    str_remove_all("\\[.*?\\]") |>
    #removes a ♪ followed by any number of characters followed by ♪
    str_remove_all("♪[^♪]*♪") |>
    #removes a ( followed by any number of characters followed by )
    str_remove_all("\\([^)]*\\)") |>
    #removes all remaining music notes
    str_remove_all("♪") |>
    #removes all *** that might've snuck in
    str_remove_all("\\*") |>
    #removes capital letter words (with periods and apostrophe's inside for words like R.J. and BELINDA'S) that begin a line and are followed by a colon!
    str_remove("^[A-Z\\.’]+( [A-Z\\.]+)? ?[1-9]?:")
}
```

## The Final Function and Iteration

The polite function has been incorporated in the code below.

``` r
get_clean_script <- function(url) {
  
  #reads in the website POLITELY
  #lets the website know we're taking
  session <- bow(url)
  #takes slowly
  html <- polite::scrape(session)
  
  #removes the first part of the html link which is identical across transcripts
  series <- str_remove(url, "https://scrapsfromtheloft.com/tv-series/") |>
    #replaces -s followed by a digit followed by any number of characters and then a - with a single -
    str_replace("-s\\d.+-", "-") |>
    #removes remaining /
    str_remove("/") |>
    #replaces all -'s with _'s
    str_replace_all("-", "_")
  
  show_script <- html |>
    #find all elements on the web page that are actually dialogue
    html_elements(".single-content p") |>
    #turn those elements into only text
    html_text2()
  
  #turn our character vector into a df
  show_df <- data.frame(show_script) 
  
  show_df <- show_df |>
    #removes the first four rows which are not actually dialogue from the show
    slice(-(1:4))
  
  #defines a function for cleaning each string in our df
  clean <- function(string) {
    string |>
      #remove a [ followed by any number of any characters and then a ]
      str_remove_all("\\[.*?\\]") |>
      #removes a ♪ followed by any number of characters followed by ♪
      str_remove_all("♪[^♪]*♪") |>
      #removes a ( followed by any number of characters followed by )
      str_remove_all("\\([^)]*\\)") |>
      #removes all remaining music notes
      str_remove_all("♪") |>
      #removes all *** that might've snuck in
      str_remove_all("\\*") |>
      #removes capital letter words (with periods and apostrophe's inside for words like R.J. and BELINDA'S) that begin a line and are followed by a colon!
      str_remove("^[A-Z\\.’]+( [A-Z\\.]+)? ?[1-9]?:")
  }
  
  show_df <- show_df |>
    mutate(show_script = 
             #cleans up all the lines with the function above
             clean(show_script)) |>
    mutate(show_script = 
             #removes extra white space
             trimws(show_script)) |>
    #first attempt to remove the extra line!
    mutate(show_script = replace_when(show_script, str_detect(show_script, "S\\d\\dE\\d\\d") ~ "")) |>
    #removes lines with no text
    filter(!show_script == '') 
  
  show_df <- show_df |>
    #returns a single cell data frame of all of the dialogue combined with spaces
    summarize(show_script = str_flatten(show_script, " "))
  
  show_df <- show_df |>
    mutate(id = series,
           #adds a new column that gives the id based on the series
           .before = "show_script") |>
    #renames to clean_words so we can rbind this thing with the santa barbara df eventually making one big df!!!
    rename("clean_words" = show_script)
  
  show_df
}
```

## Deciding on TV shows and Iteration

To compile a list of TV shows I would want to include, I compiled a list
of the available TV shows that would be relevant to the study. Their
relevance was determined using criteria in the [Project Plan
document](project_plan.md). I also included the genre of each show
(derived from the Wikipedia site of the TV show) which allowed me to
ensure a nearly even number of drama TV shows and comedy TV shows. Since
there were only 28 comedy TV shows that met the criteria, I included all
of them. I then randomly selected 32 of the remaining drama TV shows
with the following code.

Note that of the TV shows I selected, 3 were later found to not meet the
criteria (or to have formatting issued in the transcript) so these were
replaced with 3 different drama TV shows.

``` r
#just chose a random seed so that we get the same random result every time we run this
set.seed(20)

dramas <- tv_show_df |>
  #filters only shows that included the genre drama and not the genre comedy
  filter(str_detect(genre, "drama") & !str_detect(genre, "comedy")) |>
  #randomly selects 32 of these
  slice_sample(n = 32)

dramas
```

However, the above code is just to explain the process. Since some TV
shows had to be replaced, an exact reference for the list used with
genres is included in the form of the `genre_df` in the `data` folder.

``` r
genre_df <- read_csv("data/genre_reference_df.csv")
```

    Rows: 60 Columns: 3
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (2): shows, genre
    dbl (1): index

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

The next important step was the compilation of the html links to feed
through this function. Unfortunately, since each link referred to a
specific episode and there was no clear way to know which episodes were
included, this process had to be done manually. This list can also be
found in the `data` folder.

First, we will need to read in the full vector of episode html links.
These can also be found in the [data](data) folder.

``` r
episode_links = readLines("data/html")
```

Once this list of links was compiled, I was able to iterate using the
following mapping code:

``` r
scripts <- episode_links |>
  map(get_clean_script) 

df <- do.call(rbind, scripts)

df <- df |>
    #adding an index column to the df
    mutate(index = row_number()) |>
    #combining show_df to the final table so that we have access to the genre
    left_join(genre_df) |>
    #get rid of shows and the index as we don't need them anymore
    select(-c(shows, index)) |>
    #replace transcript with wahtever the genre is
    mutate(id = str_replace(id, "transcript", genre))
```

    Joining with `by = join_by(index)`

``` r
tv_show_transcripts <- df |>
  #get rid of genre
  select(-genre)
```

This code creates a private folder if there is no such folder already.

``` r
if(!dir.exists("private")) 
  dir.create("private")
```

With a private folder in place, we can write the csv file there so that
we do not have to recreate the file in the future.

``` r
write_csv(tv_show_transcripts, "private/tv_show_transcripts.csv")
```

## Overview of the Data

The resulting data frame is made up of the sixty observations of
individual scraped webpages The TV show title is listed under the `id`
column. In the `clean_wrds` column, the clean text of each page is
included. Importantly, these are divided up roughly evenly my genre.
Below we can see the resulting distribution of comedy and drama as well
as the approximate word count.

``` r
tv_show_transcripts |>
  mutate(id = case_when(str_detect(id, "comedy") ~ "comedy", 
                        str_detect(id, "drama") ~ "drama")) |>
  count(id)
```

          id  n
    1 comedy 28
    2  drama 32

``` r
tv_show_transcripts |>
  mutate(nwords = (str_count(clean_words, "\\w+"))) |>
  summarize(sum(nwords))
```

      sum(nwords)
    1      275607

``` r
sessionInfo()
```

    R version 4.6.1 (2026-06-24 ucrt)
    Platform: x86_64-w64-mingw32/x64
    Running under: Windows 11 x64 (build 26300)

    Matrix products: default
      LAPACK version 3.12.1

    locale:
    [1] LC_COLLATE=English_United States.utf8 
    [2] LC_CTYPE=English_United States.utf8   
    [3] LC_MONETARY=English_United States.utf8
    [4] LC_NUMERIC=C                          
    [5] LC_TIME=English_United States.utf8    

    time zone: America/New_York
    tzcode source: internal

    attached base packages:
    [1] stats     graphics  grDevices utils     datasets  methods   base     

    other attached packages:
     [1] polite_0.1.4    rvest_1.0.5     lubridate_1.9.5 forcats_1.0.1  
     [5] stringr_1.6.0   dplyr_1.2.1     purrr_1.2.2     readr_2.2.0    
     [9] tidyr_1.3.2     tibble_3.3.1    ggplot2_4.0.3   tidyverse_2.0.0

    loaded via a namespace (and not attached):
     [1] generics_0.1.4     xml2_1.6.0         stringi_1.8.9      hms_1.1.4         
     [5] digest_0.6.39      magrittr_2.0.5     evaluate_1.0.5     grid_4.6.1        
     [9] timechange_0.4.0   RColorBrewer_1.1-3 fastmap_1.2.0      jsonlite_2.0.0    
    [13] robotstxt_0.7.15   httr_1.4.9         selectr_0.8-0      scales_1.4.0      
    [17] cli_3.6.6          crayon_1.5.3       rlang_1.3.0        bit64_4.8.4       
    [21] withr_3.0.3        cachem_1.1.0       yaml_2.3.12        otel_0.2.0        
    [25] parallel_4.6.1     tools_4.6.1        tzdb_0.5.0         memoise_2.0.1     
    [29] ratelimitr_0.4.2   curl_8.0.0         assertthat_0.2.1   vctrs_0.7.3       
    [33] R6_2.6.1           lifecycle_1.0.5    bit_4.6.0          fs_2.1.0          
    [37] vroom_1.7.1        usethis_3.2.2      pkgconfig_2.0.3    pillar_1.11.1     
    [41] gtable_0.3.6       Rcpp_1.1.2         glue_1.8.1         xfun_0.60         
    [45] tidyselect_1.2.1   rstudioapi_0.19.0  knitr_1.51         spiderbar_0.2.5   
    [49] farver_2.1.2       htmltools_0.5.9    rmarkdown_2.31     compiler_4.6.1    
    [53] S7_0.2.2          
