# Dramaticity versus Real Talk: A Multidimensional Analysis of Linguistic Features within TV Show and Natural Discourse

### By Zach Shultz | justzach03@gmail.com | 12/3/2026

## Study comparing the register of natural discourse and TV show dialogue through Biber's 1988 multidimensional analysis

### Data sources

This analysis utilized two main data sources. 
First, the [Santa Barbara Corpus of Spoke American English](https://linguistics.ucsb.edu/research/santa-barbara-corpus-spoken-american-english) in order to represent natural discourse.
These files can be found on the website linked, but they are also included in the [data](data/SBCorpus/TRN) section of this repository. 
Second, the website [Scraps from the Loft](https://scrapsfromtheloft.com/tv-series-transcripts/) in order to represent TV show dialogue. 
Since the second data source is from a website, it will require web scraping code using `rvest` which is described in the Scraps from the [Loft pipeline](scraps_from_loft_pipeline.qmd).
Note that neither of these sources allow sharing of transformed data. 
Therefore, to replicate this repository it will be necessary to recreate any many of the data frames on the local computer. 
The pipelines, however, lay out the exact process for doing so.

### Repository Map

The following is a list of the components of this data frame with a brief description of what they do.

- [**Final Report**](final_report.md): A report on the project's RQs, method, and findings

- [Dramaticity Presentation](dramaticity_presentation.pdf): Slides from a presentation on this project

- [Project Plan](project_plan.md): for a look at the early planning stages of the project

- [Progress Report](progress_report.md): 3 progress reports explaining how the project changed

- [Multidimensional Analysis Explanation](mda.md): notes for understanding how an MDA is run

- Santa Barbara Pipeline [quarto](santa_barbara_corpus_pipeline.qmd)/[rendered](santa_barbara_corpus_pipeline.md): process for loading, cleaning, and organizing the Santa Barbara files

- [data folder](data): contains supplemental documents listed below

  - [Genre Data Frame](data/genre_reference_df.csv)
  
  - [TV Shows Textfile](data/html): vector containing links to every TV show used for the analysis
  
  - [SB Corpus Files](data/SBCorpus/TRN): folder containing the folders for scraps from the loft

- Scraps from the Loft Pipeline [quarto](scraps_from_loft_pipeline.qmd)/[rendered](scraps_from_loft_pipeline.md): process for scraping, cleaning, and organizing the TV show transcripts

- Dramaticity Pipeline [quarto](dramaticity_pipeline.qmd)/[rendered](dramaticity_pipeline.md): process for combining the two data sources, running the multidimensional analysis, and a general analysis of the results


### Data References

Du Bois, John W., Wallace L. Chafe, Charles Meyer, Sandra A. Thompson, Robert Englebretson, and Nii Martey. 2000-2005. Santa Barbara corpus of spoken American English, Parts 1-4. Philadelphia: Linguistic Data Consortium.

Scraps from the loft. (2026, June 30). https://scrapsfromtheloft.com/ 


