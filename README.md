# Dramaticity versus Real Talk: A Multidimensional Analysis of Linguistic Features within TV Show and Natural Discourse

### By Zach Shultz | justzach03@gmail.com | 12/3/2026

### Overview

This study aims to discover and describe the linguistic features that inform differences between natural discourse and TV show dialogue using Biber's 1988 Multidimensional Analysis. 
The term dramaticity is used throughout the project simply to describe texts that seem more 'stilted' or 'dramatic'. 

### Data sources

This analysis utilizes two main data sources. 
First, the [Santa Barbara Corpus of Spoke American English](https://linguistics.ucsb.edu/research/santa-barbara-corpus-spoken-american-english) is used to represent natural discourse.
These files can be found on the website linked, but they are also included in the [data](data/SBCorpus/TRN) section of this repository. 
Second, the website [Scraps from the Loft](https://scrapsfromtheloft.com/tv-series-transcripts/) is used to represent TV show dialogue. 
Since the second data source is from a website, it will require web scraping code using `rvest` which is described in the [Scraps from the Loft pipeline](scraps_from_loft_pipeline.qmd).
Note that neither of these sources allow sharing of transformed data. 
Therefore, to replicate this repository it will be necessary to recreate any many of the data frames on the local computer. 
The pipelines, however, lay out the exact process for doing so.

Du Bois, John W., Wallace L. Chafe, Charles Meyer, Sandra A. Thompson, Robert Englebretson, and Nii Martey. 2000-2005. Santa Barbara corpus of spoken American English, Parts 1-4. Philadelphia: Linguistic Data Consortium.

Scraps from the loft. (2026, June 30). https://scrapsfromtheloft.com/ 

### Repository Map

The following is a list of the components of this data frame with a brief description of what they do.

- [**Final Report**](final_report.md): A report on the project's RQs, method, and findings

- [Dramaticity Presentation](dramaticity_presentation.pdf): Slides from a presentation on this project

- [Project Plan](project_plan.md): for a look at the early planning stages of the project

- [Progress Report](progress_report.md): 3 progress reports explaining how the project changed

- [License](LICENSE.md): the license for using/duplicating this repository

- [Multidimensional Analysis Explanation](mda.md): notes for understanding how an MDA is run

- [Biber's 67 features](biber_features.md): all of Biber's 67 features explained and with examples as well as specific word and tag lists; taken from `pseudobiber`

- Santa Barbara Pipeline [quarto](santa_barbara_pipeline.qmd)/[rendered](santa_barbara_pipeline.md): process for loading, cleaning, and organizing the Santa Barbara files

- Scraps from the Loft Pipeline [quarto](scraps_from_loft_pipeline.qmd)/[rendered](scraps_from_loft_pipeline.md): process for scraping, cleaning, and organizing the TV show transcripts

- Dramaticity Pipeline [quarto](dramaticity_pipeline.qmd)/[rendered](dramaticity_pipeline.md): process for combining the two data sources, running the multidimensional analysis, and an exploration of the results

- [data folder](data): contains supplemental documents listed below

  - [Genre Data Frame](data/genre_reference_df.csv): data frame of the genre of every TV show used in the analysis 
  
  - [TV Shows Textfile](data/html): vector containing links to every TV show used in the analysis
  
  - [SB Corpus Files](data/SBCorpus/TRN): folder containing the folders for scraps from the loft
  
- [figures and graphs](figures_graphs): folder containing all of the figures and graphs created in the pipelines


