# Santa Barbara Pipeline
Zach Shultz
2026-12-08

## Prereqs

``` r
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ✔ purrr     1.2.2     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

## Intro

This document is a place for process for creating the Santa Barabara
Code pipeline.

## Cleaning the Data

The first step is to clean the .trn files from the [data](data) folder.

First, five of the files had a ‘c’ character replaced with a null
character. Using notepad++, I was able to find these characters by
searching `\x{0000}` in the regex search tab. These changes are
reflected in the trns in the `data` folder.

Additionally, the files have numerous inconsistencies in terms of tab
delimiters, comment typos, and various other issues. As a result, some
work had to be done on the files before they could even be processed.

To this end, the following function was created:

``` r
clean_files <- function(file) {

#removes comments
file <- str_subset(file, "^000", negate = TRUE) |>
  #removes mid line comments 
  str_remove("000000000.*") |>
  #indents an extra line
  str_replace("[A-Z]+: (\\d\\d?\\.)", "\n\\1") |> unlist() |>
  #removes initial tabs
  str_remove("^\t") |>
  #removes white space on the right side of text
  str_trim(side = "right") |>
  #removes speaker names followed by : with an optional _digit pattern between
  str_remove_all("[A-Z]+_?\\d?:") |>
  #removes speaker names not followed by colon as long as they are longer than 4
  str_remove_all("[A-Z]{4,}") |>
  #removes all time stamps whether a tab is between them or a space
  str_remove_all("\\d+\\.\\d+\t\\d+\\.\\d+") |>
  str_remove_all("\\d+\\.\\d+ \\d+\\.\\d+") |>
  #removes all tabs
  str_remove_all("\t")
}
```

Below, we can see the results on a test file, loaded in below.

``` r
trn_test <- "data/SBCorpus/TRN/SBC001.trn"
```

We now have only text remaining and only one column to deal with as seen
below

``` r
#read lines followed by clean_files on our test file
trn_cleaned <- clean_files(read_lines(trn_test))

trn_cleaned[1:20]
```

     [1] " ... So you don't need to go ... borrow equipment from anybody,"
     [2] "        to --"                                                  
     [3] "        ... to do the feet?"                                    
     [4] "        ... [Do the hooves]?"                                   
     [5] "      [(H)=] <YWN Well,"                                        
     [6] "           we're gonna have to find somewhere,"                 
     [7] "        to get,"                                                
     [8] "        (Hx) ... something (Hx) YWN>."                          
     [9] "  .. So,"                                                       
    [10] "        [~Mae-] --"                                             
    [11] "  [I'm gonna] (Hx) --"                                          
    [12] "  [2~Mae ~Lynne XX2]"                                           
    [13] "  [2(H) We're not2] gonna do the feet today,"                   
    [14] "        I'm gonna wait till like,"                              
    [15] "        early in the morning=,"                                 
    [16] "        .. to do those,"                                        
    [17] "        cause y- --"                                            
    [18] "        I mean you get s=o ti=red."                             
    [19] "        (H) ... n- you just,"                                   
    [20] "        ... it takes % --"                                      

In order to iterate, we will need a list of all the file paths.

``` r
#here we go into the file TRN and pull out all of the full names for the files
files <- list.files("data/SBCorpus/TRN", full.names = TRUE)
```

``` r
new_files <- files |>
  #first, we read the lines of every file
  map(read_lines) |>
  #then, we clean all of them
  map(clean_files)
```

Once this has been done, `new_files` is a list of the full documents.
Now, we need to store all of them back onto file paths. First, though,
we need a new folder. We do not want to overwrite the old files since we
might want to use them later on. Instead, we can use the same file names
but store them in a distinct place. These altered files will be added to
a private folder because we have now made an alteration to the documents
making them unable to be shared.

This code creates a private folder if there is no such folder already.

``` r
if(!dir.exists("private")) 
  dir.create("private")
```

And this code creates a new folder within private to store the cleaned
files.

``` r
#make a new folder for the fixed files inside of private
if(!dir.exists("private/SBCorpus_cleaned"))
  dir.create("private/SBCorpus_cleaned")
```

Finally, we have to create the paths for these files based on the old
ones inside of our new folder, then map our new files onto new paths and
write out the lines into those names.

``` r
#create a list of file paths
new_paths <- file.path("private/SBCorpus_cleaned",
  #this gets the name of each file from the relative path
  basename(files))

#map those files onto file paths and the lines onto those names
invisible(map2(new_files, new_paths, write_lines))
```

We now have our new files that can be read through a mapping function
without issue.

## Cleaning the text

The next step was to create a function called `clean()` that would clean
each line of the transcript. This process started with identifying
symbols that were not part of the actual dialogue and then figuring out
what they meant. I listened to audio versions of the first .trn file to
get a sense of any transcription markings I wasn’t familiar with.
Ultimately, I ended up with the following function for cleaning the
lines.

``` r
clean <- function(string) {
  string |>
  #replaces a very specific unicode symbol with apostrophe's because ONE of the files uses this
  str_replace_all("\x92", "'") |>
  #before anything, get rid of the #X# combinations cause that causes problems
  str_remove_all("[1-9]X+[1-9]") |>
  #replace a ( followed by any number of any characters but a ) and then a )
  str_remove_all("\\([^)]*\\)") |>
  #replace any < followed by any number of characters but space
  str_remove_all("<[^ ]*") |>
  #replace any number of characters but a space immediately before a >
  str_remove_all("[^ ]*>") |>
  #replace an underscore followed by a single character or an underscore by itself
  str_replace_all("_. |_", " ") |>
  #replace a tilde followed by any character but a space with an empty string
  str_remove_all("~[^ ]*") |>
  #remove each of the symbols inside, all of them
  str_remove_all("[\\[\\]+%@#=*X\\)\\(]") |>
  #remove two or more literal dots, all of them
  str_remove_all("\\.\\.+") |>
  #removes all exclamation points that precede a word
  str_replace_all("!(\\w)", "\\1") |>
  #remove two or more dashes, all of them
  str_remove_all("--+") |>
  #remove all spaces at the beginning or end of the line
  str_remove_all("^ | $") |>
  #removes numbers
  str_replace_all("[1-9]", " ") |>
  #replace any space larger than one spaces with single spaces
  str_replace_all("[ ]+", " ") |>
  #replaces any space before a period or comma with no space
  str_replace_all(" \\.", "\\.") |>
  str_replace_all(" \\,", "\\,") 
}
#clean cleans up a data frame column made up of transcription markings to make it as close as possible to only dialogue. 
```

To clean a file, we simply run it through clean as seen below. Note that
in the final function, we will need to add `read_lines` since it will
not be in the right format.

``` r
trn_clean <- clean(trn_cleaned)

trn_clean[1:20]
```

     [1] " So you don't need to go borrow equipment from anybody,"
     [2] " to"                                                    
     [3] " to do the feet?"                                       
     [4] " Do the hooves?"                                        
     [5] " Well,"                                                 
     [6] " we're gonna have to find somewhere,"                   
     [7] " to get,"                                               
     [8] " something."                                            
     [9] " So,"                                                   
    [10] " "                                                      
    [11] " I'm gonna "                                            
    [12] " "                                                      
    [13] " We're not gonna do the feet today,"                    
    [14] " I'm gonna wait till like,"                             
    [15] " early in the morning,"                                 
    [16] " to do those,"                                          
    [17] " cause y-"                                              
    [18] " I mean you get so tired."                              
    [19] " n- you just,"                                          
    [20] " it takes "                                             

Much better!

Once each individual line was cleaned, the code below as implemented to
get rid of white space, empty lines, and make sure only the
`clean_words` column was selected.

``` r
#trim white space 
trn_text <- trimws(trn_clean)
#remove empty lines
trn_text <- trn_text[trn_text !=""]
trn_text[1:20]
```

     [1] "So you don't need to go borrow equipment from anybody,"
     [2] "to"                                                    
     [3] "to do the feet?"                                       
     [4] "Do the hooves?"                                        
     [5] "Well,"                                                 
     [6] "we're gonna have to find somewhere,"                   
     [7] "to get,"                                               
     [8] "something."                                            
     [9] "So,"                                                   
    [10] "I'm gonna"                                             
    [11] "We're not gonna do the feet today,"                    
    [12] "I'm gonna wait till like,"                             
    [13] "early in the morning,"                                 
    [14] "to do those,"                                          
    [15] "cause y-"                                              
    [16] "I mean you get so tired."                              
    [17] "n- you just,"                                          
    [18] "it takes"                                              
    [19] "well,"                                                 
    [20] "it takes me longer than most people,"                  

## Merging the text

With the text being clean, we now simply have to combine all of the
lines into one continuous line.

``` r
#combine all the lines into a single line combined with spaces
clean_words <- str_c(trn_text, collapse = " ")

length(clean_words)
```

    [1] 1

This successfully collapses the data frame into a single observation.
When mapped onto all the files, it will combine each of their lines into
a single string for each of them.

## Adding to a data frame

Next, the new texts each have to be added to a data frame.

``` r
#turns line into df
trn_df <- data.frame(clean_words)
```

## Making the id column

In order to make an id column that kept track of which .trn file was
being observed, the code below was implemented.

``` r
#takes the thee numbers attached to each .trn
trn <- str_extract(trn_test, "\\d+")

trn_df <- trn_df |>
  mutate(id = str_flatten(c("trn", trn), "_"),
#creates a full name for each doc as trn_###
         .before = "clean_words")
```

## The final Function and Iteration

``` r
#creating a function to get the cleaned up words into a data frame all together
get_clean_wrds <- function(file) {

#creates a variable that we can use to make file names later
trn <- str_extract(file, "\\d+")

clean <- function(string) {
  string |>
  #replaces a very specific unicode symbol with apostrophe's because ONE of the files uses this
  str_replace_all("\x92", "'") |>
  #before anything, get rid of the #X# combinations cause that causes problems
  str_remove_all("[1-9]X+[1-9]") |>
  #replace a ( followed by any number of any characters but a ) and then a )
  str_remove_all("\\([^)]*\\)") |>
  #replace any < followed by any number of characters but space
  str_remove_all("<[^ ]*") |>
  #replace any number of characters but a space immediately before a >
  str_remove_all("[^ ]*>") |>
  #replace an underscore followed by a single character or an underscore by itself
  str_replace_all("_. |_", " ") |>
  #replace a tilde followed by any character but a space with an empty string
  str_remove_all("~[^ ]*") |>
  #remove each of the symbols inside, all of them
  str_remove_all("[\\[\\]+%@#=*X\\)\\(]") |>
  #remove two or more literal dots, all of them
  str_remove_all("\\.\\.+") |>
  #removes all exclamation points that precede a word
  str_replace_all("!(\\w)", "\\1") |>
  #remove two or more dashes, all of them
  str_remove_all("--+") |>
  #remove all spaces at the beginning or end of the line
  str_remove_all("^ | $") |>
  #removes numbers
  str_replace_all("[1-9]", " ") |>
  #replace any space larger than one spaces with single spaces
  str_replace_all("[ ]+", " ") |>
  #replaces any space before a period or comma with no space
  str_replace_all(" \\.", "\\.") |>
  str_replace_all(" \\,", "\\,") 
}
#clean cleans up a character vector of transcription markings to make it as close as possible to only text 

#Read in the file and use clean() to clean up a data frame
trn_clean <- clean(read_lines(file))

#Getting the rows of dialogue into a single cell of dialogue

#trim white space 
trn_text <- trimws(trn_clean)
#remove empty lines
trn_text <- trn_text[trn_text !=""]

#combine all the lines into a single line combined with spaces
clean_words <- str_c(trn_text, collapse = " ")

#turn the file into a data frame 
trn_df <- data.frame(clean_words)


trn_df <- trn_df |>
#creates a full name for each doc as trn_###
  mutate(id = str_flatten(c("trn", trn), "_"),
         .before = "clean_words")

trn_df
}
```

The code below was used to create a list of every file name from the new
folder.

``` r
cleaned_files <- list.files("private/SBCorpus_cleaned", full.names = TRUE)
```

And finally, the code below was used to map this function onto every
file in the files list.

``` r
list_files <- cleaned_files |>
  map(get_clean_wrds) 

sb_data_frame <- bind_rows(list_files)
```

With a private folder in place, we can write the csv file there so that
we do not have to recreate the file in the future.

``` r
write_csv(sb_data_frame, "private/sb_data_frame.csv")
```

## Overview of the Data

The resulting data frame is made up of the sixty observations of
individual transcripts. The transcript number is listed under the `id`
column. In the `clean_wrds` column, the clean text of each transcript is
included. Below, we can also see our approximate word count for this set
of data.

``` r
sb_data_frame |>
  mutate(nwords = (str_count(clean_words, "\\w+"))) |>
  summarize(sum(nwords))
```

      sum(nwords)
    1      263335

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
     [1] lubridate_1.9.5 forcats_1.0.1   stringr_1.6.0   dplyr_1.2.1    
     [5] purrr_1.2.2     readr_2.2.0     tidyr_1.3.2     tibble_3.3.1   
     [9] ggplot2_4.0.3   tidyverse_2.0.0

    loaded via a namespace (and not attached):
     [1] bit_4.6.0          gtable_0.3.6       jsonlite_2.0.0     crayon_1.5.3      
     [5] compiler_4.6.1     tidyselect_1.2.1   parallel_4.6.1     scales_1.4.0      
     [9] yaml_2.3.12        fastmap_1.2.0      R6_2.6.1           generics_0.1.4    
    [13] knitr_1.51         pillar_1.11.1      RColorBrewer_1.1-3 tzdb_0.5.0        
    [17] rlang_1.3.0        stringi_1.8.9      xfun_0.60          S7_0.2.2          
    [21] bit64_4.8.4        otel_0.2.0         timechange_0.4.0   cli_3.6.6         
    [25] withr_3.0.3        magrittr_2.0.5     digest_0.6.39      grid_4.6.1        
    [29] vroom_1.7.1        rstudioapi_0.19.0  hms_1.1.4          lifecycle_1.0.5   
    [33] vctrs_0.7.3        evaluate_1.0.5     glue_1.8.1         farver_2.1.2      
    [37] rmarkdown_2.31     tools_4.6.1        pkgconfig_2.0.3    htmltools_0.5.9   
