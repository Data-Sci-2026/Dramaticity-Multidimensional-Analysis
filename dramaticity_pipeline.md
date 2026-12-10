# Dramaticity Pipeline
Zach Shultz
2026-12-08

## Prereqs

In addition to tidyverse packages, `corrplot`, `mda.biber`, `spacyr`,
`udpipe`, and `quanteda` will all need to be installed.

Additionally, an installation of python (3.10+) is required to utilize
spaCy R. Once these are installed, everything can be completed within R
as described below.

[Information on spaCy](https://spacy.io/usage)

``` r
library(tidyverse)
library(corrplot)
library(lme4)
library(mda.biber)
library(spacyr)
library(quanteda)
library(udpipe)
library(pseudobibeR)
library(RplotterPkg)
library(ggplot2)
```

## Intro

This pipeline describes the process of completing the MDA. See the
[Santa Barbara Pipeline](santa_barbara_pipeline.md) and the [Scraps from
the Loft Pipeline](scraps_from_loft_pipeline.md) for information on how
the component data frames were assembled and where the data came from.

This document is used to describe how the individual data frames were
combined, the shape of the resulting data frame, and the steps of the
analysis. Finally, it will also go over the results, define the
dimensions, and conduct an analysis on relevant features. If more
details are needed to explain the steps of the MDA, see the [MDA
document](mda.md). A more formal exploration of the results is
documented in the [Dramaticity Final Report](final_report.md) document.

## Creating all_transcripts DF

First, we load in the `tv_show_transcripts` pipeline as a csv.

``` r
tv_show_df <- read.csv("private/tv_show_transcripts.csv")
```

Then, we can load in the SB data frame.

``` r
sb_df <- read.csv("private/sb_data_frame.csv")
```

Finally, we combine the two data frames.

``` r
all_transcripts <- rbind(sb_df, tv_show_df)

all_transcripts <- all_transcripts|>
  #renaming the first column to id and the second column to text as that is what is expected for the pseudobiber pipeline below
  rename(text = "clean_words",
         doc_id = "id")
```

Now we can save these documents to our private folder!

``` r
write_csv(all_transcripts, "private/all_transcripts.csv")
```

Optional Exclusion:

There is a possibility that some texts in the Santa Barbara Corpus
represent outliers for the current study. These texts are one-way
discourses such as lectures, speeches, and sermons. There are ten of
these documents and they are listed below. In duplicating this analysis,
it may be wise to exclude these outliers (the df
`all_transcripts_limited` demonstrates how). For the present study, this
path was explored briefly. However, the changes to the features which
make up factor 2 (discussed below) were minimal. Only a single new
feature was added and no features were removed. The changes were much
more significant for factor 1 which lost 13 significant features and
gained none. However, due to limited time and the ultimate focus of our
analysis on factor 2, it was decided to forgo the exclusion. Future
reproductions of this project are encouraged to explore excluding these
documents as it *could* make factor 1 more pertinent to an understanding
of dramaticity.

``` r
outliers <- c("trn_012", "trn_202", "trn_021", "trn_025", "trn_027", "trn_030", "trn_038", "trn_040", "trn_054", "trn_055")

all_transcripts_limited <- all_transcripts |>
  #filter out all document in the outliers vector
  filter(!doc_id %in% outliers)
```

## Summary `all_transcripts`

Below is some summary information about what is included in
all_transcripts.

Number of rows and columns in our df and breakdown of genre:

``` r
nrow(all_transcripts)
```

    [1] 120

``` r
ncol(all_transcripts)
```

    [1] 2

``` r
all_transcripts |>
  #creating groups for counts
  mutate(doc_id = case_when(str_detect(doc_id, "trn") ~ "natural", 
                            str_detect(doc_id, "comedy") ~ "comedy", 
                            str_detect(doc_id, "drama") ~ "drama")) |>
  mutate(nwords = (str_count(text, "\\w+"))) |>
  count(doc_id)
```

       doc_id  n
    1  comedy 28
    2   drama 32
    3 natural 60

Approximate number of words in our df:

``` r
all_transcripts |>
  #creates a word count column
  mutate(nwords = (str_count(text, "\\w+"))) |>
  summarize(sum(nwords))
```

      sum(nwords)
    1      538942

Approximate number of words by category:

``` r
all_transcripts |>
  mutate(doc_id = case_when(str_detect(doc_id, "trn") ~ "natural", 
                            str_detect(doc_id, "comedy") ~ "comedy", 
                            str_detect(doc_id, "drama") ~ "drama")) |>
  #creates a word count column
  mutate(nwords = (str_count(text, "\\w+"))) |>
  group_by(doc_id) |>
  summarize(sum(nwords))
```

    # A tibble: 3 × 2
      doc_id  `sum(nwords)`
      <chr>           <int>
    1 comedy         116947
    2 drama          158660
    3 natural        263335

## Tagging all_transcripts and Getting Factor Loadings

In order to parse the data, it is necessary to use spaCy to tag all of
the words in the document. Luckily, `pseudobiber` has a built in, simple
process for doing this. Then, another function from `pseudobiber` can be
used to get the 67 linguistic features created by Biber. For more
details on the process, see
[here](https://github.com/browndw/pseudobibeR). Note that this package
and the following were created by David Brown, a linguist at CMU!

First, we can ensure that all texts are normalized and in a corpus
format. A glimpse of the corpus format can be seen below.

``` r
# 1. Read the texts and normalize typographic quotes (’ -> ')
all_transcripts$clean_words <- utf8::utf8_normalize(all_transcripts$clean_words, map_quote = TRUE)
#creates a new data type (corpus) that is required for the rest of the pipeline
corp <- corpus(all_transcripts)

#glimpse of what corpus format looks like
corp
```

Next, we will download an English parsing model through `udpipe`. This
is essentially a wrapper that allows R users to run tagging and parsing.

``` r
# 2. Parse with udpipe. The model only needs to be downloaded once. For the first time, use code below.
#if not loaded already in private folder, download
if(!file.exists("private/english-ewt-ud-2.5-191206.udpipe"))
  model <- udpipe_download_model(language = "english")
```

``` r
#if not already in private folder, assign to ud_model
if(!file.exists("private/english-ewt-ud-2.5-191206.udpipe"))
  ud_model <- udpipe_load_model(model$file_model)

#if it is already in private, simply assign that to ud_model
if(file.exists("private/english-ewt-ud-2.5-191206.udpipe"))
  ud_model <- udpipe_load_model("private/english-ewt-ud-2.5-191206.udpipe")
```

And parse each character in the corpus. This process takes some time,
around ten minutes.

``` r
parsed <- udpipe_annotate(ud_model, x = as.character(corp), doc_id = docnames(corp))
```

Note that we are also going to create a data frame version of parsed.
This will be useful later on in the analysis section.

``` r
#if there already is a parsed_df, read it in
if(file.exists("private/parsed_df.csv"))
  parsed_df <- read_csv("private/parsed_df.csv")
```

    Rows: 673797 Columns: 14
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (9): doc_id, sentence, token, lemma, upos, xpos, feats, dep_rel, misc
    dbl (4): paragraph_id, sentence_id, token_id, head_token_id
    lgl (1): deps

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
#if there isn't, turn our parsed object into a df
if(!file.exists("private/parsed_df.csv")) 
  parsed_df <- as.data.frame(parsed)

#and then save it to private
if(!file.exists("private/parsed_df.csv"))
  write_csv(parsed_df, "private/parsed_df.csv")
```

Finally, we can get the features which will be used in the second half
of functions. This function also takes some time to run, about 2-3
minutes. These features are normalized (counts are divided by total
number of words in the text and multiplied by 1000).

``` r
# 3. Count the features: one row per document
#if this document hasn't already been created and saved to private, create it from biber(parsed)
if(!file.exists("private/features.csv"))
  features <- biber(parsed)
```

Code for saving features as the features as a csv for later:

``` r
#if there is a features file already, load it in
if(file.exists("private/features.csv"))
  features <- read_csv("private/features.csv")

#if there isn't, save our new features document from above
if(!file.exists("private/features.csv"))
  write_csv(features, "private/features.csv")
```

## Getting Factor Loadings

As can be seen in the `features` data structure, we have feature counts
for each text. These can now be run through another series of functions
to get the overall factor loadings for the 67 linguistic features for
each text.

Once read in, the process described
[here](https://cran.r-project.org/web/packages/mda.biber/vignettes/introduction.html)
is used to run the MDA. This is the second half of David Brown’s
pipeline!

### Preparing Groups

Note that the documents are being given new names below such that each
individual file is represented by it’s category without more specific
information. For instance, each comedy TV show will only be known as
comedy. This is necessary since we are comparing the groups as a whole.

``` r
#first we are assigning our data set to the variable d
features_grouped <- features |>
  #then, we are modifying a column called doc_id to rename columns that contain either "comedy", "drama" or "trn" with "comedy", "drama", and "natural". 
  mutate(doc_id = case_when(str_detect(doc_id, "comedy") ~ "comedy",
                            str_detect(doc_id, "drama") ~ "drama",
                            str_detect(doc_id, "trn") ~ "natural")) |>
  #then we are modifying our new column so the strings are factors
  mutate(doc_id = as.factor(doc_id)) |>
  #removes the columns with values = 0
  select(where(~ any(. != 0)))
```

This changes the labels of the id column so that our groups are formed,
turns them into factors, and removes any columns with 0 instances. Any
features not observed should not be there to run a proper MDA as below.

### Determining Ideal Number of Factors

The next step in the analysis is to decide on how many factors should be
formed from the factor loadings. See the [MDA](mda.md) document for more
details on this important decision.

``` r
screeplot_mda(features_grouped)
```

![](figures_graphs/unnamed-chunk-18-1.png)

A screeplot displays ‘eigenvalues’. Simply put, it groups feature
weights based on their impact on the data. Large feature loadings will
therefore be grouped together, medium feature loadings grouped together,
and so on.

The ‘elbow’ is a term used to describe the cut off point where the
features being grouped are not particularly impactful in terms of their
predictive power. Visually, it is where the line becomes less steep.
Anything at or below the elbow is considered ‘scree’.

In this case, we have decided to use the AF (accelerated factor) value
to determine the elbow. This is a mathematical measure of where the line
first begins to curve. Since there are two points above that, we should
include two factors Note that there is no easy way to determine the
elbow or how many factors to include. If it is found that more factors
might better suit an understanding of the data, re-analysis should be
done.

In order to be sure that an MDA is worth running, we want to see that
there is high correlation and inverse correlation among textual
features. While this step is expected for textual features, it is still
nice to run to be sure.

``` r
#cor below finds the covariance of our features
variance_features <- cor(features_grouped[,-1], method = "pearson")

corrplot(variance_features, type = "upper", order = "hclust", tl.col = "black", tl.srt = 45, diag = F, tl.cex = 0.5)
```

![](figures_graphs/unnamed-chunk-19-1.png)

As we can see, there are multiple areas of dark blue (high correlation)
and dark red (high inverse correlation). Therefore, we know that a
multidimensional analysis makes sense for these groups.

### Running the MDA

Next we are running the MDA. Essentially, we are getting mean scores for
the significant feature loadings within each factor (\>.35).

``` r
#now for the actual mda, n_factors refers to the number of factors, which we have determined should be 2
mda_results <- mda_loadings(features_grouped, n_factors = 2)
```

And below we can see these mean values:

``` r
#returns df of mean scores for each group on each factor
factor_scores <- attributes(mda_results)$group_means

factor_scores
```

        group    Factor1    Factor2
    1  comedy -0.4063865  -9.641276
    2   drama  3.3317098 -10.431191
    3 natural -1.5872649  10.062564

Immediately, we can see a substantial difference between Factor 1 and
Factor 2. While drama scores quite distinctly from the other two groups
in Factor 1, natural is quite distinct from the TV show groups in Factor
2. A deeper analysis of the differences between these two factors will
lead to a better understanding of where dramaticity comes into play.
These differences can be even better visualized in graphic form.

Below are the most correlated features by factor (for positive values.
Negative values that are the most correlated at the very bottom).

``` r
#note that mda_results contains the raw values while specifying loadings gets us the values normalized around 0
#values arranged in descending order for factor 1
attributes(mda_results)$loadings |> arrange(-Factor1)
```

                                      Factor1      Factor2
    f_44_mean_word_length         0.917618683 -0.360802002
    f_39_prepositions             0.791399304  0.176947204
    f_16_other_nouns              0.748254730 -0.400875028
    f_14_nominalizations          0.668069450  0.026803782
    f_17_agentless_passives       0.652140966  0.158139788
    f_40_adj_attr                 0.535292769  0.036751431
    f_15_gerunds                  0.456882193  0.253837040
    f_18_by_passives              0.456834204 -0.002041751
    f_27_past_participle_whiz     0.428333154 -0.057529408
    f_28_present_participle_whiz  0.421854336 -0.178714748
    f_30_that_obj                 0.406312093  0.182779904
    f_57_verb_suasive             0.392510387 -0.126766285
    f_43_type_token               0.373395321 -0.838171465
    f_31_wh_subj                  0.367766821 -0.045063332
    f_64_phrasal_coordination     0.353303743  0.055260912
    f_24_infinitives              0.327228387 -0.412768308
    f_45_conjuncts                0.322435739  0.234700410
    f_33_pied_piping              0.305824834  0.020338677
    f_58_verb_seem                0.296388502 -0.054801585
    f_48_amplifiers               0.295017432  0.114399157
    f_51_demonstratives           0.288850149  0.253337597
    f_02_perfect_aspect           0.283695567  0.074398452
    f_34_sentence_relatives       0.283148561  0.217833253
    f_29_that_subj                0.273647844  0.291568829
    f_46_downtoners               0.192475692 -0.170725465
    f_25_present_participle       0.154381675  0.271978489
    f_35_because                  0.154312612  0.318664952
    f_21_that_verb_comp           0.144451039 -0.011941679
    f_36_though                   0.127147886  0.037291234
    f_26_past_participle          0.112072595  0.140841952
    f_04_place_adverbials         0.111449825  0.118718972
    f_22_that_adj_comp            0.097361555 -0.038181857
    f_32_wh_obj                   0.064389971 -0.029730654
    f_55_verb_public              0.057120722  0.342155527
    f_66_neg_synthetic            0.019475331 -0.479669445
    f_05_time_adverbials          0.017507458 -0.185546942
    f_20_existential_there        0.009851697  0.337927838
    f_13_wh_question             -0.004481128 -0.563142311
    f_08_third_person_pronouns   -0.005091207  0.500619007
    f_01_past_tense              -0.021035373  0.403098489
    f_61_stranded_preposition    -0.028852035  0.498928687
    f_37_if                      -0.047710458  0.147853883
    f_11_indefinite_pronouns     -0.049247142 -0.428642155
    f_38_other_adv_sub           -0.128933866  0.385413333
    f_65_clausal_coordination    -0.132609072  0.777277681
    f_52_modal_possibility       -0.166501222 -0.332124811
    f_54_modal_predictive        -0.168822569  0.694750479
    f_53_modal_necessity         -0.169149744 -0.311903312
    f_62_split_infinitive        -0.199071203  0.085987104
    f_60_that_deletion           -0.225973758 -0.063755179
    f_47_hedges                  -0.226526286  0.128512201
    f_41_adj_pred                -0.248509296 -0.023267464
    f_63_split_auxiliary         -0.262795443  0.011070538
    f_50_discourse_particles     -0.341846003  0.370582994
    f_07_second_person_pronouns  -0.353892475 -0.680125719
    f_23_wh_clause               -0.362788105 -0.239553756
    f_06_first_person_pronouns   -0.376132258 -0.410485975
    f_59_contractions            -0.380857719  0.974338873
    f_19_be_main_verb            -0.395226274  0.292347414
    f_67_neg_analytic            -0.428958862  0.874282781
    f_10_demonstrative_pronoun   -0.433313176  0.394149240
    f_56_verb_private            -0.451254882  0.245920545
    f_12_proverb_do              -0.467222976  0.069600491
    f_03_present_tense           -0.481098596 -0.182900850
    f_49_emphatics               -0.526833942  0.108207461
    f_09_pronoun_it              -0.540570268  0.388947622
    f_42_adverbs                 -0.607777476  0.297992314

``` r
#descending order for factor 2
attributes(mda_results)$loadings |> arrange(-Factor2)
```

                                      Factor1      Factor2
    f_59_contractions            -0.380857719  0.974338873
    f_67_neg_analytic            -0.428958862  0.874282781
    f_65_clausal_coordination    -0.132609072  0.777277681
    f_54_modal_predictive        -0.168822569  0.694750479
    f_08_third_person_pronouns   -0.005091207  0.500619007
    f_61_stranded_preposition    -0.028852035  0.498928687
    f_01_past_tense              -0.021035373  0.403098489
    f_10_demonstrative_pronoun   -0.433313176  0.394149240
    f_09_pronoun_it              -0.540570268  0.388947622
    f_38_other_adv_sub           -0.128933866  0.385413333
    f_50_discourse_particles     -0.341846003  0.370582994
    f_55_verb_public              0.057120722  0.342155527
    f_20_existential_there        0.009851697  0.337927838
    f_35_because                  0.154312612  0.318664952
    f_42_adverbs                 -0.607777476  0.297992314
    f_19_be_main_verb            -0.395226274  0.292347414
    f_29_that_subj                0.273647844  0.291568829
    f_25_present_participle       0.154381675  0.271978489
    f_15_gerunds                  0.456882193  0.253837040
    f_51_demonstratives           0.288850149  0.253337597
    f_56_verb_private            -0.451254882  0.245920545
    f_45_conjuncts                0.322435739  0.234700410
    f_34_sentence_relatives       0.283148561  0.217833253
    f_30_that_obj                 0.406312093  0.182779904
    f_39_prepositions             0.791399304  0.176947204
    f_17_agentless_passives       0.652140966  0.158139788
    f_37_if                      -0.047710458  0.147853883
    f_26_past_participle          0.112072595  0.140841952
    f_47_hedges                  -0.226526286  0.128512201
    f_04_place_adverbials         0.111449825  0.118718972
    f_48_amplifiers               0.295017432  0.114399157
    f_49_emphatics               -0.526833942  0.108207461
    f_62_split_infinitive        -0.199071203  0.085987104
    f_02_perfect_aspect           0.283695567  0.074398452
    f_12_proverb_do              -0.467222976  0.069600491
    f_64_phrasal_coordination     0.353303743  0.055260912
    f_36_though                   0.127147886  0.037291234
    f_40_adj_attr                 0.535292769  0.036751431
    f_14_nominalizations          0.668069450  0.026803782
    f_33_pied_piping              0.305824834  0.020338677
    f_63_split_auxiliary         -0.262795443  0.011070538
    f_18_by_passives              0.456834204 -0.002041751
    f_21_that_verb_comp           0.144451039 -0.011941679
    f_41_adj_pred                -0.248509296 -0.023267464
    f_32_wh_obj                   0.064389971 -0.029730654
    f_22_that_adj_comp            0.097361555 -0.038181857
    f_31_wh_subj                  0.367766821 -0.045063332
    f_58_verb_seem                0.296388502 -0.054801585
    f_27_past_participle_whiz     0.428333154 -0.057529408
    f_60_that_deletion           -0.225973758 -0.063755179
    f_57_verb_suasive             0.392510387 -0.126766285
    f_46_downtoners               0.192475692 -0.170725465
    f_28_present_participle_whiz  0.421854336 -0.178714748
    f_03_present_tense           -0.481098596 -0.182900850
    f_05_time_adverbials          0.017507458 -0.185546942
    f_23_wh_clause               -0.362788105 -0.239553756
    f_53_modal_necessity         -0.169149744 -0.311903312
    f_52_modal_possibility       -0.166501222 -0.332124811
    f_44_mean_word_length         0.917618683 -0.360802002
    f_16_other_nouns              0.748254730 -0.400875028
    f_06_first_person_pronouns   -0.376132258 -0.410485975
    f_24_infinitives              0.327228387 -0.412768308
    f_11_indefinite_pronouns     -0.049247142 -0.428642155
    f_66_neg_synthetic            0.019475331 -0.479669445
    f_13_wh_question             -0.004481128 -0.563142311
    f_07_second_person_pronouns  -0.353892475 -0.680125719
    f_43_type_token               0.373395321 -0.838171465

Below, we can see each of our groups along both factors. Note that I am
using the term dimension in the code below. This is because as we begin
to compare our groups along the factors, it is more accurate to treat it
as a dimension.

``` r
#mapping the mean factor scores centered around 0
d1_stick <- stickplot_mda(mda_results, n_factor = 1)
d2_stick <- stickplot_mda(mda_results, n_factor = 2)

#now we can increase the size of the text and make it bold. We can also change the x axis to dimension 1
d1_stick <- d1_stick + 
  labs(y = "Dimension 1") +
  theme(axis.title = element_text(size = 20, face = "bold"))

#here we are increasing the size of some of the aesthetic layers. This makes it easier to see the group names and their circles on the graph
d1_stick$layers[[1]]$aes_params$size <- 5
d1_stick$layers[[2]]$aes_params$size <- 5

#same for d2
d2_stick <- d2_stick + 
  labs(y = "Dimension 2") +
  theme(axis.title = element_text(size = 20, face = "bold"))

#and the same
d2_stick$layers[[1]]$aes_params$size <- 5
d2_stick$layers[[2]]$aes_params$size <- 5

#final results
d1_stick
```

![](figures_graphs/unnamed-chunk-24-1.png)

``` r
d2_stick
```

![](figures_graphs/unnamed-chunk-24-2.png)

This graph is a useful tool for understanding what the factor analysis
does. Based on the mean scores we saw earlier, the graph places all
groups around 0. Since scores are averaged around 0, it is very easy to
see how the different groups are on opposite ends of the spectrum for
this factor

``` r
#creates a stick plot with significant features listed
d1_heat <- heatmap_mda(mda_results, n_factor = 1)
```

    Registered S3 method overwritten by 'car':
      method           from
      na.action.merMod lme4

``` r
d2_heat <- heatmap_mda(mda_results, n_factor = 2)

d1_heat
```

![](figures_graphs/unnamed-chunk-25-1.png)

``` r
d2_heat
```

![](figures_graphs/unnamed-chunk-25-2.png)

By including the relevant features, things become even clearer. One
important reminder is that highly positive and highly negative features
(such as mean word length and adverbs) are in a trade off relationship.
Among these groups, as the mean length of a word increases we would
expect fewer adverbs to be present and vice versa.

## Running a Linear Model

A good next step in the analysis is to determine whether these groupings
are significantly different within each factor. In other words, how well
is group membership explained by the factor loadings for each factor.
The groups will be the independent variable and factor loadings will be
the dependent variable.

To do this, we will first need a data frame made up of the loadings for
each document. Then, we will have to ensure that the data is ordered by
order in the data frame, not alphabetized.

``` r
#make m_df_1 into a data frame of the feature loadings separated by factor
m_df_1 <- mda_results |>
  select(group, Factor1) |>
  as.data.frame()

m_df_2 <- mda_results |>
  select(group, Factor2) |>
  as.data.frame()
```

``` r
#ok we need to make sure group is treated properly
m_df_1$group <- as.factor(m_df_1$group)

m_df_2$group <- as.factor(m_df_2$group)
```

Next, we should take a look at the data summary statistics

``` r
summary(m_df_1)
```

         group       Factor1        
     comedy :28   Min.   :-30.0452  
     drama  :32   1st Qu.: -8.3488  
     natural:60   Median : -0.7361  
                  Mean   :  0.0000  
                  3rd Qu.:  7.3407  
                  Max.   : 52.0611  

``` r
summary(m_df_2)
```

         group       Factor2       
     comedy :28   Min.   :-17.951  
     drama  :32   1st Qu.: -9.940  
     natural:60   Median : -3.391  
                  Mean   :  0.000  
                  3rd Qu.: 10.658  
                  Max.   : 21.301  

From the above summary, we can see that our mean is 0, since these
numbers of have been standardized around 0. Our quartiles are generally
balanced, though factor 1 may have some skew.

And now we create our models. We will get an analysis of variance table
as well as a summary statistics table with p-value, f-value, and r
squared being the main units to report and consider.

``` r
#linear model
model_d1 <- lm(Factor1 ~ group, data = m_df_1)

#analysis of variance
anova(model_d1)
```

    Analysis of Variance Table

    Response: Factor1
               Df Sum Sq Mean Sq F value Pr(>F)
    group       2    511  255.50  1.3082 0.2742
    Residuals 117  22851  195.31               

``` r
#results of the model 
summary(model_d1)
```

    Call:
    lm(formula = Factor1 ~ group, data = m_df_1)

    Residuals:
        Min      1Q  Median      3Q     Max 
    -28.458  -7.477  -1.385   6.717  53.648 

    Coefficients:
                 Estimate Std. Error t value Pr(>|t|)
    (Intercept)   -0.4064     2.6411  -0.154    0.878
    groupdrama     3.7381     3.6164   1.034    0.303
    groupnatural  -1.1809     3.1985  -0.369    0.713

    Residual standard error: 13.98 on 117 degrees of freedom
    Multiple R-squared:  0.02187,   Adjusted R-squared:  0.005153 
    F-statistic: 1.308 on 2 and 117 DF,  p-value: 0.2742

We can see from both the analysis of variance table and the summary of
the model that the groups’ mean scores in D1 are not significantly
different. Only about 2% of the variance in the scores is being detected
and p\>.05.

``` r
model_d2 <- lm(Factor2 ~ group, data = m_df_2)

anova(model_d2)
```

    Analysis of Variance Table

    Response: Factor2
               Df  Sum Sq Mean Sq F value    Pr(>F)    
    group       2 12159.9  6080.0   265.3 < 2.2e-16 ***
    Residuals 117  2681.4    22.9                      
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

``` r
summary(model_d2)
```

    Call:
    lm(formula = Factor2 ~ group, data = m_df_2)

    Residuals:
         Min       1Q   Median       3Q      Max 
    -13.4417  -2.5845   0.2363   2.9391  11.2379 

    Coefficients:
                 Estimate Std. Error t value Pr(>|t|)    
    (Intercept)   -9.6413     0.9047 -10.657   <2e-16 ***
    groupdrama    -0.7899     1.2388  -0.638    0.525    
    groupnatural  19.7038     1.0957  17.984   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 4.787 on 117 degrees of freedom
    Multiple R-squared:  0.8193,    Adjusted R-squared:  0.8162 
    F-statistic: 265.3 on 2 and 117 DF,  p-value: < 2.2e-16

To the contrary, for D2 the groups’ mean scores do appear to be
significantly different. D2 is accounting for about 81% of the variance
and the p-value is highly significant.

Checking residuals for bell curve shape.

``` r
#save residuals to a variable name
res_d1 = (residuals(model_d1))

#make a histogram using the residuals
res_d1 |>
  data.frame() |>
  ggplot(aes(x = res_d1)) +
  geom_histogram()
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](figures_graphs/unnamed-chunk-31-1.png)

``` r
res_d2 = (residuals(model_d2))

res_d2 |>
  data.frame() |>
  ggplot(aes(x = res_d2)) +
  geom_histogram()
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](figures_graphs/unnamed-chunk-31-2.png)

Both histograms show fairly minimal skew.

Let’s also plot the different dimensions on boxplots to better
understand these results.

``` r
ggplot(m_df_1, aes(x = group, y = Factor1, fill = group)) +
  geom_boxplot() +
  labs(y = "Dimension1")
```

![](figures_graphs/unnamed-chunk-32-1.png)

``` r
ggplot(m_df_2, aes(x = group, y = Factor2, fill = group)) +
  geom_boxplot() +
  labs(y = "Dimension2"
       )
```

![](figures_graphs/unnamed-chunk-32-2.png)

SO, I think this tells us a lot about the data. In particular, we can
see that Factor 1 shows far more overlap between the groups. In
particular, natural has a massive spread and their are document outliers
that exceed even the highest scoring TV show within the drama group.
Note that some of these outliers were removed by removing the one way
discourses discussed at the beginning of this document. Another sign
that to make dimension 1 more accurate, removing these may be
worthwhile.

## Separating the dimensions

In order to actually define our factors as dimensions, let’s create two
dfs. Each will depict the relevant linguistic features (positive and
negative) in order of their significance or how strongly they seem to
occur within the dimension. As a terminology note, some of the variable
names below use ‘dimension’ rather than ‘factor’. This is because these
will be used later on in an exploration of the dimensions. These are
still factors, but as we begin to interpret them, it is more accurate to
use the term dimension.

``` r
loadings <- attributes(mda_results)$loadings

#creating a new document of just the loadings
loadings
```

                                      Factor1      Factor2
    f_01_past_tense              -0.021035373  0.403098489
    f_02_perfect_aspect           0.283695567  0.074398452
    f_03_present_tense           -0.481098596 -0.182900850
    f_04_place_adverbials         0.111449825  0.118718972
    f_05_time_adverbials          0.017507458 -0.185546942
    f_06_first_person_pronouns   -0.376132258 -0.410485975
    f_07_second_person_pronouns  -0.353892475 -0.680125719
    f_08_third_person_pronouns   -0.005091207  0.500619007
    f_09_pronoun_it              -0.540570268  0.388947622
    f_10_demonstrative_pronoun   -0.433313176  0.394149240
    f_11_indefinite_pronouns     -0.049247142 -0.428642155
    f_12_proverb_do              -0.467222976  0.069600491
    f_13_wh_question             -0.004481128 -0.563142311
    f_14_nominalizations          0.668069450  0.026803782
    f_15_gerunds                  0.456882193  0.253837040
    f_16_other_nouns              0.748254730 -0.400875028
    f_17_agentless_passives       0.652140966  0.158139788
    f_18_by_passives              0.456834204 -0.002041751
    f_19_be_main_verb            -0.395226274  0.292347414
    f_20_existential_there        0.009851697  0.337927838
    f_21_that_verb_comp           0.144451039 -0.011941679
    f_22_that_adj_comp            0.097361555 -0.038181857
    f_23_wh_clause               -0.362788105 -0.239553756
    f_24_infinitives              0.327228387 -0.412768308
    f_25_present_participle       0.154381675  0.271978489
    f_26_past_participle          0.112072595  0.140841952
    f_27_past_participle_whiz     0.428333154 -0.057529408
    f_28_present_participle_whiz  0.421854336 -0.178714748
    f_29_that_subj                0.273647844  0.291568829
    f_30_that_obj                 0.406312093  0.182779904
    f_31_wh_subj                  0.367766821 -0.045063332
    f_32_wh_obj                   0.064389971 -0.029730654
    f_33_pied_piping              0.305824834  0.020338677
    f_34_sentence_relatives       0.283148561  0.217833253
    f_35_because                  0.154312612  0.318664952
    f_36_though                   0.127147886  0.037291234
    f_37_if                      -0.047710458  0.147853883
    f_38_other_adv_sub           -0.128933866  0.385413333
    f_39_prepositions             0.791399304  0.176947204
    f_40_adj_attr                 0.535292769  0.036751431
    f_41_adj_pred                -0.248509296 -0.023267464
    f_42_adverbs                 -0.607777476  0.297992314
    f_43_type_token               0.373395321 -0.838171465
    f_44_mean_word_length         0.917618683 -0.360802002
    f_45_conjuncts                0.322435739  0.234700410
    f_46_downtoners               0.192475692 -0.170725465
    f_47_hedges                  -0.226526286  0.128512201
    f_48_amplifiers               0.295017432  0.114399157
    f_49_emphatics               -0.526833942  0.108207461
    f_50_discourse_particles     -0.341846003  0.370582994
    f_51_demonstratives           0.288850149  0.253337597
    f_52_modal_possibility       -0.166501222 -0.332124811
    f_53_modal_necessity         -0.169149744 -0.311903312
    f_54_modal_predictive        -0.168822569  0.694750479
    f_55_verb_public              0.057120722  0.342155527
    f_56_verb_private            -0.451254882  0.245920545
    f_57_verb_suasive             0.392510387 -0.126766285
    f_58_verb_seem                0.296388502 -0.054801585
    f_59_contractions            -0.380857719  0.974338873
    f_60_that_deletion           -0.225973758 -0.063755179
    f_61_stranded_preposition    -0.028852035  0.498928687
    f_62_split_infinitive        -0.199071203  0.085987104
    f_63_split_auxiliary         -0.262795443  0.011070538
    f_64_phrasal_coordination     0.353303743  0.055260912
    f_65_clausal_coordination    -0.132609072  0.777277681
    f_66_neg_synthetic            0.019475331 -0.479669445
    f_67_neg_analytic            -0.428958862  0.874282781

Below, we are splitting the factors up into their own data frames and
only keeping loadings above the postive threshold or below the negative
threshold.

``` r
#we have set our threshold at .35 or -.35 as is standard
threshold <- 0.35

# Factor 1, taking only the factor 1 loadings above the absolute threshold
dim1_positive <- loadings[loadings$Factor1 >= threshold, ]
dim1_negative <- loadings[loadings$Factor1 <= -threshold, ]

# Factor 2, taking only the factor 1 loadings above the absolute threshold
dim2_positive <- loadings[loadings$Factor2 >= threshold, ]
dim2_negative <- loadings[loadings$Factor2 <= -threshold, ]

#creating factor 1 positive by itself with the factors in descending order
dim1_positive <- dim1_positive |>
  select(Factor1) |>
  arrange(desc(Factor1))

#creating factor 1 negative by itself with the factors in ascending order
dim1_negative <- dim1_negative |>
  select(Factor1) |>
  arrange(Factor1)

#combine the vectors
dim1 <- dim1_positive |>
  rbind(dim1_negative)


#creating factor 2 positive by itself with the factors in ascending order
dim2_positive <- dim2_positive |>
  select(Factor2) |>
  arrange(desc(Factor2))

#creating factor 2 negative by itself with the factors in ascending order
dim2_negative <- dim2_negative |>
  select(Factor2) |>
  arrange(Factor2)

#combine the vectors
dim2 <- dim2_positive |>
  rbind(dim2_negative)

#results
dim1
```

                                    Factor1
    f_44_mean_word_length         0.9176187
    f_39_prepositions             0.7913993
    f_16_other_nouns              0.7482547
    f_14_nominalizations          0.6680695
    f_17_agentless_passives       0.6521410
    f_40_adj_attr                 0.5352928
    f_15_gerunds                  0.4568822
    f_18_by_passives              0.4568342
    f_27_past_participle_whiz     0.4283332
    f_28_present_participle_whiz  0.4218543
    f_30_that_obj                 0.4063121
    f_57_verb_suasive             0.3925104
    f_43_type_token               0.3733953
    f_31_wh_subj                  0.3677668
    f_64_phrasal_coordination     0.3533037
    f_42_adverbs                 -0.6077775
    f_09_pronoun_it              -0.5405703
    f_49_emphatics               -0.5268339
    f_03_present_tense           -0.4810986
    f_12_proverb_do              -0.4672230
    f_56_verb_private            -0.4512549
    f_10_demonstrative_pronoun   -0.4333132
    f_67_neg_analytic            -0.4289589
    f_19_be_main_verb            -0.3952263
    f_59_contractions            -0.3808577
    f_06_first_person_pronouns   -0.3761323
    f_23_wh_clause               -0.3627881
    f_07_second_person_pronouns  -0.3538925

``` r
dim2
```

                                   Factor2
    f_59_contractions            0.9743389
    f_67_neg_analytic            0.8742828
    f_65_clausal_coordination    0.7772777
    f_54_modal_predictive        0.6947505
    f_08_third_person_pronouns   0.5006190
    f_61_stranded_preposition    0.4989287
    f_01_past_tense              0.4030985
    f_10_demonstrative_pronoun   0.3941492
    f_09_pronoun_it              0.3889476
    f_38_other_adv_sub           0.3854133
    f_50_discourse_particles     0.3705830
    f_43_type_token             -0.8381715
    f_07_second_person_pronouns -0.6801257
    f_13_wh_question            -0.5631423
    f_66_neg_synthetic          -0.4796694
    f_11_indefinite_pronouns    -0.4286422
    f_24_infinitives            -0.4127683
    f_06_first_person_pronouns  -0.4104860
    f_16_other_nouns            -0.4008750
    f_44_mean_word_length       -0.3608020

Above we can see each factor with only it’s total number of significant
features organized from most significant to least significant, first
positive then negative.

``` r
nrow(dim1)
```

    [1] 28

``` r
nrow(dim2)
```

    [1] 20

Factor 1 is slightly larger with 28 significant features while factor 2
has 20 significant features.

## Defining Dimensions

We will now define both of the dimensions. The exploration follows
Biber’s recommended procedure. For a full list of the features with
examples, see Biber [Features](biber_features.md). These interpretations
make use of various past literature by Biber, Kozloff, Bednarek, and
Quaglio.

### Dimension 1

``` r
d1_stick
```

![](figures_graphs/unnamed-chunk-36-1.png)

Dimension 1 is slightly larger and is composed of 15 positive features
and 13 negative ones. It groups comedy and natural discourse closer
together on one end and drama on the other.

``` r
#positive features
dim1 |>
  #find features that aren't negative
  filter(!str_detect(Factor1, "-"))
```

                                   Factor1
    f_44_mean_word_length        0.9176187
    f_39_prepositions            0.7913993
    f_16_other_nouns             0.7482547
    f_14_nominalizations         0.6680695
    f_17_agentless_passives      0.6521410
    f_40_adj_attr                0.5352928
    f_15_gerunds                 0.4568822
    f_18_by_passives             0.4568342
    f_27_past_participle_whiz    0.4283332
    f_28_present_participle_whiz 0.4218543
    f_30_that_obj                0.4063121
    f_57_verb_suasive            0.3925104
    f_43_type_token              0.3733953
    f_31_wh_subj                 0.3677668
    f_64_phrasal_coordination    0.3533037

**High Information Density:** Most of the positive features essentially
boil down to higher information density. This fits in with Kozloff’s
idea that one key ways TV show dialogue differs from natural discourse
is “communication of the narrative” (p. 33). `Mean word length`,
`prepositions`, higher nouns overall (`other nouns`), `nominalizations`,
`agentless passives`, `attributive adjectives`, and `gerunds`, which
make up the six largest weights, all suggest that their texts are more
focused on information, specificity, and description (Biber,
pp. 105-106). Higher counts of nouns and other nominative forms suggest
this high information load. `TTR` supports this through a greater count
of new words rather than repeated ones, which could also come from the
more complex, sometimes fantastical, settings for drama. `TTR` could
also be suggesting that natural discourse is more repetitive (or
involved). `Phrasal coordination`, while much less significant, also
suggest this idea of more densely packed information through introducing
more entities. These features make sense for the drama category as a
genre distinction since often dramas have more convoluted plots and need
to communicate the narrative to viewers through dialogue (Kozloff). To
the contrary, comedies often place less emphasis on complex plots and
are generally situated in a normal, grounded world.

**Elaborated verbal explanation:** For verbal communication, several
features have been considered methods for quickly expanding on
information in a verbal context. `Passed participle WHIZ` and
`present participle whiz` allow for elaboration on nouns more fluidly in
conversation (Biber, p. 105) and `'that' in object position` is
similarly a way to elaborate on topics in conversation. The high use of
these suggest that drama uses dialogue as a way to transfer information
to the viewer (Kozloff, Bednarek).

**Technical Language:** `Agentless passives` and `by passives`
co-occurring could suggest more technical language where the emphasis is
on procedure (Biber, p. 112). A fairly large portion of drama TV shows
were procedurals of some kind and some were medical based TV shows.
These types of settings might use these constructions more often because
of that setting.

**Persuasion:** Lastly, `verb suasives` are [persuasive
verbs](biber_features.md). These do not fit very clearly with the other
features, but their co-occurrence suggests that in addition to high
information loads, drama also features characters that are often making
requests or demands of each other. This may be one of the few features
worth looking at from dimension 1 for dramaticity.

``` r
#negative features
dim1 |>
  #find features that are negative
  filter(str_detect(Factor1, "-"))
```

                                   Factor1
    f_42_adverbs                -0.6077775
    f_09_pronoun_it             -0.5405703
    f_49_emphatics              -0.5268339
    f_03_present_tense          -0.4810986
    f_12_proverb_do             -0.4672230
    f_56_verb_private           -0.4512549
    f_10_demonstrative_pronoun  -0.4333132
    f_67_neg_analytic           -0.4289589
    f_19_be_main_verb           -0.3952263
    f_59_contractions           -0.3808577
    f_06_first_person_pronouns  -0.3761323
    f_23_wh_clause              -0.3627881
    f_07_second_person_pronouns -0.3538925

**Low information density:** Multiple features suggest low information
density, inversely occurring with the positive features. These include
`adverbs`, `pronount it`, `emphatics`, `proverb do`, `private verbs`,
`demonstrative pronouns`, `analytic negatives`, `be as the main verb`,
`contractions`, `1st person pronouns`, `WH clauses`, and
`2nd person pronouns`. In other words, every feature except for
`past tense` relates almost directly to Biber’s first dimension of
information density.

**Narratives:** Unusually low rates of past tense most likely suggests
dramas rarely use narratives in their dialogue. This has been found to
be the case by Quaglio and will be mirrored in dimension 2.

In conclusion, dimension 1 generally measures the different information
loads that are being carried depending on the type of discourse being
depicted. When looking at the average natural conversation (which varies
greatly) we see a lower information density. Much of the space of
language in conversation is taken up by repetitions. Natural discourse
is highly interactive and usually informal and casual. Al-Surmi and
Quaglio have found that comedy patterns more similarly to natural
discourse in this way.

These features showcase that dialogue in drama is often meant to convey
meaning to an interlocutor that is not present (ie an audience)
(Kozloff, Bednarek). Real natural discourse also shows clausal features
that show more impromptu methods of elaboration. This suggests that this
dimension also takes into account methods of elaboration. It is worth
remembering that this dimension did not find significant differences in
the group mean scores. This could be because among all three groups, the
information density varies greatly.

Dimension 1 can be described as: **high information and planned
elaboration - low information and high interactivity/impromptu
elaboration**

### Dimension 2

``` r
d2_stick
```

![](figures_graphs/unnamed-chunk-39-1.png)

This dimension has much more promise to showcase those features that
represent dramaticity. It is a smaller dimension made up of only 11
positive features and 9 negative ones. Natural discourse is grouped on
the positive side while comedy and drama are grouped on the negative
side. Already, this seems to suggest a dimension that is better dividing
TV show discourse from Natural discourse.

``` r
#positive features
dim2 |>
  filter(!str_detect(Factor2, "-"))
```

                                 Factor2
    f_59_contractions          0.9743389
    f_67_neg_analytic          0.8742828
    f_65_clausal_coordination  0.7772777
    f_54_modal_predictive      0.6947505
    f_08_third_person_pronouns 0.5006190
    f_61_stranded_preposition  0.4989287
    f_01_past_tense            0.4030985
    f_10_demonstrative_pronoun 0.3941492
    f_09_pronoun_it            0.3889476
    f_38_other_adv_sub         0.3854133
    f_50_discourse_particles   0.3705830

**Vagueness and Informality:** Some of the positive features are
repeated from dimension 1, suggesting that these are particularly potent
features for creating a cline displaying natural-comedy-drama. These
include `contractions`, `negative analytics`, `demonstrative pronoun`,
and `pronoun it`. All of these suggest that for the TV shows sampled,
there is a specific and clear nature to the language compared with
natural discourse (Biber). `Contractions` and `negative analytic`
elements are both easier to use with processing constraints such as in a
conversation (Biber, p. 106). TV shows are pre-written and rehearsed, so
these processing constraints are not an issue. And as mentioned at
length in the first dimension, TV show writers want the audience to
follow the dialogue easily. `Demonstrative pronouns` and `pronoun it`
have lower weights but generally suggest the same differences above.
Both are ways of quickly referring to things throughout a conversation,
representing high interactivity. However for TV shows, high use of these
functions can come off as unclear or vague (Bednarek). Quaglio discusses
informality and vagueness as being features where comedy and natural
discourse differ. For his comparison, he found the Friends was even
*more* informal than natural discourse. However, we seem to have a more
nuanced finding. Features like `discourse particles` and
`stranded prepositions` both co-occur positively on dimension 2. These
features mark some amount of informality. Many of the vague features
listed above can also come off as less formal.

**Narrative Language:** `Third person pronouns` and `past tense` are
associated with narrative language (Biber p. 109). Quaglio has an entire
chapter devoted to differences in how narratives are portrayed in
natural discourse versus television. Ultimately, both mediums make use
of narratives, but natural discourse seems to use it far more often. In
this way, the findings of this dimension comparison mirror findings by
Quaglio.

**Impromptu elaboration:** Next, we have `clausal coordination` and
`adverbial subordinators`. These are all discourse features that show
that natural discourse features more impromptu elaborations. In a TV
show, lots of elaboration is somewhat reserved for special moments like
monologues. For example, `clausal coordinators`, a highly weighted
feature, exemplifies how often people combine clauses using conjunctions
in natural discourse. An easy way to clarify what you are saying,
expand, and carry on conversation is to coordinate a new conjunction
(Biber). `Adverbial subordinators` function similarly. We saw in
dimension 1 that drama had elaboration, but it was more planned
elaboration in comparison.

**Softened Argumentation:** `Predictive modals` are somewhat on their
own. They were the only significant modal found in either dimension. A
micro-analysis later on might help us better explain their presense.

``` r
#negative features
dim2 |>
  filter(str_detect(Factor2, "-"))
```

                                   Factor2
    f_43_type_token             -0.8381715
    f_07_second_person_pronouns -0.6801257
    f_13_wh_question            -0.5631423
    f_66_neg_synthetic          -0.4796694
    f_11_indefinite_pronouns    -0.4286422
    f_24_infinitives            -0.4127683
    f_06_first_person_pronouns  -0.4104860
    f_16_other_nouns            -0.4008750
    f_44_mean_word_length       -0.3608020

**Specificity:** For negative features, `TTR`, `other nouns`, and
`mean word length` are opposites of vagueness and impromptu elaboration
respectively. `TTR` suggests that both genres use more specialized terms
and more specific language. High counts of nouns, similar to the first
dimension, suggest more information density and more specificity.
`Synthetic negatives` require more processing and again suggest the
pre-written nature of TV show scripts. However, we see some nuance.
`Indefinite pronouns` are also linked with more vague language, but they
seem to be occurring less often in natural discourse and more often in
TV show dialogue. This is more in line with Quaglio’s finding that the
sitcom Friends uses more informal language (though `indefinite pronouns`
are not specifically mentioned in his analysis). To that end, we can say
that while some aspects of the language in TV shows may be more
specified, there are also parts that are more vague. It is possible that
in procedural TV shows in particular, `indefinite pronouns` come up
frequently for introducing and discussing less important or unknown
characters while in natural discourse this is not necessary as often.

**Planned elaboration:** `Synthetic negatives` require more processing
compared to `analytic negatives` and could therefore suggest the
pre-written nature of TV show scripts (Biber).

**Narratives:** Higher rates of both `second` and
`first persons pronouns` directly relates to the narrative component. In
Biber’s fourth dimension, these features inversely co-occur with
narratives suggesting that drama and comedies utilize narratives far
less than natural discourse.

**Character Desires (and more):** A couple features appear to be quite
multi-functional in their use. `Infinitives` are somewhat difficult to
place. Similar to `suasive verbs` in dimension 1, they have been linked
to persuasive elements in text. However, if it were about persuasion, we
would expect to see more examples of other elements that suggest
persuasion mixed in such as `verb suasives` and various types of
`modals`. In fact, we see the opposite. `Predictive modals` are positive
in dimension 2, meaning `infinitives` are in complementary distribution
with them. It is possible that more formal or emphatic methods of
persuasion are used in TV show discourse, but there is not necessarily
evidence of `infinitives` being more emphatic. Why then are
`infinitives` found in dimension 2? From a more micro-analysis of the
texts, it seems that `infinitives` occur more in drama (and to some
extent comedy) because they are a means of expressing a character’s
internal desires or feelings. Expressions such as “want to” are
particularly prevalent. `WH-questions` deserves their own explanation.
This feature has actually been found to be more frequent in TV show
discourse before, and has been studied by Bednarek, Quaglio, and
Kozloff. Basically, it is well accounted that `WH-questions` are more
common in TV show discourse. In a TV show, questions create intrigue,
explain the plot, raise the stakes, and are a method for revealing
character’s inner thoughts and feelings.

In conclusion, dimension 2 is related to dimension 1 in some ways and
there is certainly some cross-over. However, rather than a focus on
information extent and methods of elaboration, it focuses more on the
form the content takes and the sorts of structures required. Namely, it
characterizes TV shows as more formal (contractions, stranded
prepositions), character focused (wh-questions), and containing
infrequent narrations.

We could then describe this dimension as **informal/vague and relatively
narrative to formal/clear and character driven**

## Deep Dive into Features

So, which features can be said to represent dramaticity? In a sense, all
of them. While a distinction can be made (or indeed many distinctions)
between the manner in which these features make a text *seem* more
dramatic (what their function is within a discourse), those distinctions
are debated in the literature and often depend on the particular show. A
TV show that consists of friends talking over the dinner table versus
one with doctors performing operations will obviously differ. However,
the use of a multidimensional analysis which looks at various genres is
that we can see broad patterns that often occur for any given TV show or
natural discourse.

Our two dimensions are currently:

**Dimension 1: high information and planned elaboration - low
information and high indexicality/impromptu elaboration**

**Dimension 2: informal/vague and relatively narrative to formal/clear
and character driven**

But another, more general way of putting them would be:

**Dimension 1: Plot/Content heavy - Plot/Content light**

**Dimension 2: TV Show - Natural Discourse**

While this interpretation is not perfect, it lines up well with other
literature. Quaglio examines four characteristics for which comedy is
distant from Natural discourse: “Vague language, Emotional language,
Informal Language, and Narrative language.” While Quaglio is only
looking at one comedy and no TV shows from the drama genre, informality,
vagueness, and narratives were all present in Dimension 2 to some
extent. Some of these did not match Quaglio’s findings (notably
vagueness), but that could be for a variety of reasons. From Kozloff’s
perspective, at least 3 features, “anchorage of the diegesis and
characters,” “character revelation,” and “opportunities for ‘star
turns,’” are present to some extent in dimension 2 as well.
Additionally, WH-questions, explored by Bednarek, emerge as a prevalent
feature. All of this suggests that dimension 2 is stronger and matches
findings from previous literature. On top of this, we see from the
results of our linear model that the differences in mean scores is
significant for dimension 2.

It is time to dive into some specific examples to provide evidence for
these dimensions and to explore which particular features may best
showcase dramaticity. Based on a review of previous literature, the
factor weights, and with a general preference for dimension 2, three
categories have been created to explain how dramaticity emerges from
dimension 2. Because dramaticity is multi functional, it is more
accurate to break up the features it presents as important to some
extent. While these categories have different reasons for differing,
they all contribute to dramaticity. Additionally, groupings like this
are similar to qualitative groupings made by past literature, making it
easier to mirror previous findings.

Interactivity:

- predictive modals

- clausal coordination

Character focus:

- Wh-questions

- first person pronouns

- infinitives

Narratives:

- third person pronouns

- past tense

- second person pronouns \*

- first person pronouns \*

- these features will not be analyzed in depth, but do contribute to the
  overall category

To explore these features, we will need a data frame created from
`parsed` from which we can find particular patterns, get examples, and
create common pairings. Luckily, we did this above (see running the
MDA).

Note that this is simply the spaCy tagging for every document. This is
not the Biber tagging. In order to get Biber counts, we will have to
find how the features were counted and then search through `parsed_df`.

We will also sometimes want to reproduce word counts in order to
normalize features to see meaningful totals that line up with graphing
`features`.

Rough word counts:

``` r
word_counts <- parsed_df |>
  #separate into our 3 groups
  mutate(group = case_when(str_detect(doc_id, "trn") ~ "natural",
                           str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama")) |>
  group_by(group) |>
  #get the total number of words for each group
  summarise(total_words = n(), .groups = "drop")

word_counts
```

    # A tibble: 3 × 2
      group   total_words
      <chr>         <int>
    1 comedy       147922
    2 drama        198271
    3 natural      327604

### Interactivity

#### Predictive Modals

To start, let’s visualize what the counts say about the distribution of
predictive modals in the data.

``` r
modal_pred <- features |> 
  #select doc_id and the relevant feature
  select(doc_id, f_54_modal_predictive) 

modal_pred_graph <- modal_pred |>
  #merge our 3 groups
  mutate(doc_id = case_when(str_detect(doc_id, "trn") ~ "natural",
                            str_detect(doc_id, "comedy") ~ "comedy",
                            str_detect(doc_id, "drama") ~ "drama")) 

ggplot(modal_pred_graph, aes(x = doc_id, y = f_54_modal_predictive, fill = doc_id)) +
  geom_boxplot() +
  labs(x = "Genre", y = "Count of Predictive Modals", title = "Predictive Modals") +
  theme(legend.position = "none")
```

![](figures_graphs/unnamed-chunk-43-1.png)

The above box plot is made up of the individual texts for each group.
The score to the left is a normalized count of the feature in question.
These will be used throughout the analysis. Predictive Modals were one
of the most highly weighted positive features within Dimension 2. From
the graph above, we can see why. While natural discourse still has quite
a spread, there is not very much overlap between groups. So, natural
discourse uses predictive modals at a very high rate compared with
either other genre. Why is this the case?

We can use our [dictionary list](biber_features.md) to get a list of the
lemmas and tags used to find and measure predictive modals.

    $f_54_modal_predictive
    [1] "will_md"  "would_md" "shall_md" "'d_md"    "'ll_md"   "wo_md"    "sha_md" 

We can also search parsed_df to find what tag md refers to.

``` r
#first off, what is md?
unique(parsed_df$xpos)
```

     [1] "RB"    "PRP"   "VBP"   "VB"    "TO"    "NN"    "IN"    ","     "DT"   
    [10] "NNS"   "."     "UH"    "VBG"   "NNP"   "WRB"   "JJ"    "VBZ"   "RBR"  
    [19] "JJS"   "CC"    "WDT"   "MD"    "PDT"   "PRP$"  "VBD"   "VBN"   "HYPH" 
    [28] "CD"    "EX"    ":"     "WP"    "RP"    "POS"   "JJR"   "RBS"   "SYM"  
    [37] "GW"    "ADD"   "''"    "NFP"   "FW"    "AFX"   "NNPS"  "WP$"   "``"   
    [46] "$"     "LS"    "XX"    "-LRB-" "-RRB-"

Then, using parsed_df, we can search for the most common predictive
modals for each text.

``` r
pred_modal <- parsed_df |>
  #create categories again 
  mutate(group = case_when(str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama",
                           str_detect(doc_id, "trn") ~ "natural")) |>
  #filter for modals tag
  filter(str_detect(xpos, "^(MD)"), 
         #filter for any of the accepted lemmas in the lemma column
         str_detect(lemma, "(will|would|shall|'d|'ll|wo|sha)")) |>
  #group by the category
  group_by(group) |>
  #count the lemma and name the column frequency
  count(lemma, name = "frequency") |>
  #put them in order of frequency and only take the most common 10
  slice_max(order_by = frequency, n = 3) 

pred_modal |>
  ggplot(aes(x = lemma, y = frequency, fill = group)) +
  geom_bar(stat = "identity", position = "dodge")
```

![](figures_graphs/unnamed-chunk-45-1.png)

``` r
pred_modal
```

    # A tibble: 10 × 3
    # Groups:   group [3]
       group   lemma frequency
       <chr>   <chr>     <int>
     1 comedy  would       276
     2 comedy  will        169
     3 comedy  shall         3
     4 comedy  two           3
     5 drama   would       339
     6 drama   will        333
     7 drama   shall        10
     8 natural would      1271
     9 natural will       1040
    10 natural shall        17

Looking at the actual words, we see that ‘would’ and ‘will’ are the most
important modals for determining these counts by far. To find out why
this is the case, let’s take a closer look at an example from each of
our groups.

``` r
modal_examps <- parsed_df |>
  #create our groups
  mutate(group = case_when(str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama",
                           str_detect(doc_id, "trn") ~ "natural")) |>
  #detect modals 
  filter(str_detect(xpos, "MD"),
         #detect predictive modals
         str_detect(lemma, "(will|would|shall|'d|'ll|wo|sha)")) |>
  #selects the main columns we want
  select(c(doc_id, sentence_id, sentence, token, lemma, upos, feats))


#normalized count
modal_count <- parsed_df |>
  mutate(group = case_when(str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama",
                           str_detect(doc_id, "trn") ~ "natural")) |>
  filter(str_detect(xpos, "MD"),
         str_detect(lemma, "(will|would|shall|'d|'ll|wo|sha)")) |>
  group_by(group) |>
    summarise(modal_count = n(), .groups = "drop")
  
modal_count <- modal_count |>
  left_join(word_counts, by = "group") |>
  mutate(normalized = (modal_count / total_words) * 1000)

modal_count
```

    # A tibble: 3 × 4
      group   modal_count total_words normalized
      <chr>         <int>       <int>      <dbl>
    1 comedy          454      147922       3.07
    2 drama           685      198271       3.45
    3 natural        2338      327604       7.14

``` r
modals_pitt_42_sheldon <- modal_examps |>
  #filter out only the 3 examples we want
  filter(doc_id == "the_pitt_drama" | doc_id == "trn_042" | doc_id == "young_sheldon_comedy") 

#raw count by word
modals_pitt_42_sheldon |>
  group_by(doc_id) |>
  count(lemma)
```

    # A tibble: 7 × 3
    # Groups:   doc_id [3]
      doc_id               lemma     n
      <chr>                <chr> <int>
    1 the_pitt_drama       will     13
    2 the_pitt_drama       would    22
    3 trn_042              shall     1
    4 trn_042              will     11
    5 trn_042              would    19
    6 young_sheldon_comedy will      8
    7 young_sheldon_comedy would     4

We can immediately see that our comedy example features far fewer
’will’s and ’would’s. The natural example and the drama example are
actually quite close in their rates, in fact this time the drama is
slightly higher overall. Why is this the case?

In the natural discourse, we see a lot of assertions through predictive
modals in persuasion.

TRN

1 KENDRA: Her mom **would** know. I’ll have Melanie call you.

2 KITTY: Oh,

3 KENDRA: Her mom call you,

4 KITTY: right, right, her mom **wouldn’t** lie

For example, in trn 42, we see a family argument. On line 1, Kendra, the
daughter, argues that her friend’s mom would support her version of the
story. This is in an attempt to convince her mom that she is telling the
truth. In this way, it is often used as an argumentative style and one
that is apparently extremely common in natural discourse. One reason
might be that it is a softening of arguments we do not see as frequently
in TV.

The Pitt

SPEAKER 1: But you have to understand that **will** be the last test
that we **would** do.

SPEAKER 2: If it comes back that there’s no blood flow to Nick’s brain,
it **would** confirm beyond a shadow of a doubt that there’s been brain
death, which **would** mean that he’s gone.

SPEAKER 1: Then we wait and see.

In the example from the Pitt, we see a similar example of discourse
centered around assertions. In the example, the speakers are doctors
trying to decide how to proceed with a patient. Since The Pitt is a
medical procedure for which each season covers a single day, it makes
sense that it would have frequent examples of individuals making
assertions. Young Sheldon did not have any of these densely clustered
predictive modals.

So, overall, we can say that as speakers try to express their points of
view on events that occurred, they frequently use predictive modals as a
tactic for convincing other interlocutors of their perspective. Why is
this more frequent in natural discourse? It is possible that since TV
shows are generally less interactive than natural discourse, they make
less use of features that are heavily utilized in interactive settings.
When people talk in real life, it often centers on these kinds of
arguments, soft back and forth conversations in which people try to
convince each other of things. In TV shows, while this strategy is
certainly showcased, it is sparser than in natural discourse (in most
cases). While it would require a deeper analysis, it is possible that
drama and comedy disprefer predictive modals because they are less
‘dramatic’ or ‘interesting’.

#### clausal coordination

Again, we will start with a visualization of clausal coordination.

``` r
clausal_coord <- features |> 
  select(doc_id, f_65_clausal_coordination) 

clausal_coord_graph <- clausal_coord |>
  mutate(doc_id = case_when(str_detect(doc_id, "trn") ~ "natural",
                            str_detect(doc_id, "comedy") ~ "comedy",
                            str_detect(doc_id, "drama") ~ "drama")) |>
  arrange(doc_id)

ggplot(clausal_coord_graph, aes(x = doc_id, y = f_65_clausal_coordination, fill = doc_id)) +
  geom_boxplot() +
  labs(x = "Genre", y = "Count of Clausal Coordination", title = "Clausal Coordination") +
  theme(legend.position = "none")
```

![](figures_graphs/unnamed-chunk-47-1.png)

Here we see a distribution very similar to predictive modals. We can use
similar tactics above to find only coordinating clauses. Though this
time, it was a bit more complicated. In the [R documentation of the
github for
mda.biber](https://github.com/browndw/pseudobibeR/blob/main/R/parse_functions.R),
we find the following code which was implemented for finding coordinated
clauses.

    df[["f_65_clausal_coordination"]] <- tokens %>%
        dplyr::group_by(.data$doc_id) %>%
        dplyr::filter(
          .data$tag == "CC",
          .data$dep_rel != "ROOT",
          (
            dplyr::lead(.data$dep_rel == "nsubj") |
              dplyr::lead(.data$dep_rel == "nsubj", 2) |
              dplyr::lead(.data$dep_rel == "nsubj", 3)
          )
        ) %>%
        dplyr::tally() %>%
        dplyr::rename(f_65_clausal_coordination = "n")

Using this code, we can create a data frame made up of the coordinated
conjunctions.

``` r
clausal_coord <- parsed_df |>
  #get everything in the order the sentences should go in
  arrange(doc_id, sentence_id, token_id) |>
  #group by the categories
  group_by(doc_id) |>
  #find coordinating cunjunction tags
  filter(xpos == "CC",
         #exclude dependency relations not equal to root
         dep_rel != "root",
         (
           #lead basically finds following values so we can compare to make sure they're still subjects
           lead(dep_rel == "nsubj") |
             lead(dep_rel == "nsubj", 2) |
             lead(dep_rel == "nsubj", 3)
         )) |>
  mutate(group = case_when(str_detect(doc_id, "trn") ~ "natural",
                           str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama")) 

#normalized counts
claus_count <- parsed_df |>
  arrange(doc_id, sentence_id, token_id) |>
  group_by(doc_id) |>
  filter(xpos == "CC",
         dep_rel != "root",
         (
           lead(dep_rel == "nsubj") |
             lead(dep_rel == "nsubj", 2) |
             lead(dep_rel == "nsubj", 3)
         )) |>
  mutate(group = case_when(str_detect(doc_id, "trn") ~ "natural",
                           str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama")) |>
  group_by(group) |>
  summarise(claus_count = n(), .groups = "drop")

claus_count <- claus_count |>
  left_join(word_counts, by = "group") |>
  mutate(normalized = (claus_count / total_words) * 1000)

claus_count
```

    # A tibble: 3 × 4
      group   claus_count total_words normalized
      <chr>         <int>       <int>      <dbl>
    1 comedy         1260      147922       8.52
    2 drama          1736      198271       8.76
    3 natural        5934      327604      18.1 

``` r
#similar to above, we find 3 specific examples
clausal_white_sunny_31 <- clausal_coord |>
  filter(doc_id == "trn_031" | doc_id == "the_white_lotus_drama" | doc_id == "its_always_sunny_in_philadelphia_comedy")
```

Based on both the raw and regularized numbers, natural discourse clearly
uses clausal coordination to a greater extent on average. Let’s look at
some specific examples and consider why.

``` r
clausal_white_sunny_31 |>
  group_by(doc_id) |>
  count(lemma) |>
  #graph comparing lemma counts by doc_id
  ggplot(aes(x = lemma, y = n, fill = doc_id)) +
  geom_bar(stat = "identity", position = "dodge")
```

![](figures_graphs/unnamed-chunk-49-1.png)

Looks like these shows follow the overall trend very closely with comedy
having the fewest clausal coordinators.

Natural: SHERRY: She just has these little things that come every once
in a while **and** they’re always serious.

BETH: Why does she think she had a kidney infection.

ROSEMARY: Well she’s got .. a pain, at .. at her waist, in the back, on
one side only, **and** she’s not, going to the bathroom as often as she
should, even though she’s drinking gallons of water

We can immediately see that natural discourse frequently uses clausal
coordinators simply to expand on thoughts and more thoroughly describe a
situation. It is very easy to use coordinators to elaborate on points
fluidly in conversation.

We can see a similar pattern in the excerpts below. The coordinators are
essentially being used for the same purpose. However, the distribution
of these coordinators is very different. For TV shows, these pop up
commonly in monologues, or at least lengthy segments of speech. In those
cases, they serve their purpose: to highlight that the main speaker is
elaborating on a subject. They might even serve especially well at this
since we are conditioned to expect more information from these
coordinators. For natural discourse, these kinds of elaborations pop up
all over.

Its Always Sunny in Philadelphia:

SPEAKER 1: My whole life, I thought I had shit for brains, mainly
because my mom would stick a Tootsie Roll in my ear when I slept.
**And** I would wake up and find it **and** I would think there was
actually shit in my brains. Leaking out of your head at night? I think
it’s because she loved me so much **and** she wanted to keep me at home,
you know?

\[Charlie\] Sure, yeah.

SPEAKER 1: And then I wised up **and** I caught on to her love ruse,
**and** I realized that I probably did have some kind of disorder.”

The White Lotus:

SPEAKER 1: The room is– is beautiful, **and** we have this ocean view,
**and** we face west, so we get these incredible sunsets.

SPEAKER 2: Yeah.

SPEAKER 1: You’d love Hawaii. Everything’s so lush. Where we are, it
isn’t so overdeveloped. **And** there’s all of this amazing food and
pastries.”

#### Summary

Both clausal coordinators and predictive modals are examples of how TV
shows utilize a sampling method to make dialogue *feel* interactive
without feeling too repetitive. They can also use these features in
particular situations, such as first person narratives, to evoke
specific emotions, a key feature of TV discourse (Kozloff). These
features are quite similar in distribution between the drama and comedy
genres.

### Character Focus

#### WH Questions

``` r
wh <- features |> 
  select(doc_id, f_13_wh_question) 

wh_graph <- wh |>
  mutate(doc_id = case_when(str_detect(doc_id, "trn") ~ "natural",
                            str_detect(doc_id, "comedy") ~ "comedy",
                            str_detect(doc_id, "drama") ~ "drama")) |>
  arrange(doc_id)

ggplot(wh_graph, aes(x = doc_id, y = f_13_wh_question, fill = doc_id)) +
  geom_boxplot() +
  labs(x = "Genre", y = "Count of WH Questions", title = "WH Questions") +
  theme(legend.position = "none")
```

![](figures_graphs/unnamed-chunk-50-1.png)

WH Questions are most common in the comedy genre followed by drama, and
finally natural discourse. The frequency of WH Questions in TV shows has
actually been examined at length and this finding is yet another example
of this trend. Let’s explore why this occurs through specific examples
in the corpus.

``` r
#raw counts
wh_questions <- parsed_df |>
  group_by(doc_id) |>
  filter(str_detect(xpos, "^W") == T,
         upos != "DET" & lead(dep_rel == "aux"),
         (lag(upos == "PUNCT", default = T) |
            lag(upos == "PUNCT", 2, default = T))) |>
  mutate(group = case_when(str_detect(doc_id, "trn") ~ "natural",
                           str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama")) 


wh_count <- parsed_df |>
  group_by(doc_id) |>
  filter(str_detect(xpos, "^W") == T,
         upos != "DET" & lead(dep_rel == "aux"),
         (lag(upos == "PUNCT", default = T) |
            lag(upos == "PUNCT", 2, default = T))) |>
  mutate(group = case_when(str_detect(doc_id, "trn") ~ "natural",
                           str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama")) |>
  group_by(group) |>
  summarise(wh_count = n(), .groups = "drop")

wh_count <- wh_count |>
  left_join(word_counts, by = "group") |>
  mutate(normalized = (wh_count / total_words) * 1000)

wh_count
```

    # A tibble: 3 × 4
      group   wh_count total_words normalized
      <chr>      <int>       <int>      <dbl>
    1 comedy       481      147922       3.25
    2 drama        587      198271       2.96
    3 natural      590      327604       1.80

``` r
#similar to above, we find 3 specific examples
wh_trn_057 <- wh_questions |>
  filter(doc_id == "trn_057" | doc_id == "beauty_in_black_drama" | doc_id == "curb_your_enthusiasm_comedy")
```

In this case, our raw counts differ from the normalized trend. By
looking at the numbers normalized per thousand, we see the trend from
the graph above. Let’s take a look at our specific examples.

``` r
wh_trn_057 |>
  filter(doc_id == "trn_057" | doc_id == "beauty_in_black_drama" | doc_id == "curb_your_enthusiasm_comedy") |>
  group_by(doc_id) |>
  count(lemma) |>
  #comparing lemma counts by doc_id
  ggplot(aes(x = lemma, y = n, fill = doc_id)) +
  geom_bar(stat = "identity", position = "dodge")
```

![](figures_graphs/unnamed-chunk-52-1.png)

These results are quite shocking! Admittedly, these are TV shows with
*particularly* high counts, but the trend holds true for many of the TV
shows. Why is this the case?

In the natural discourse below, Nick is a judo instructor. He is trying
to teach his students a new throw. His question at the end is
rhetorical, and likely meant to encourage the student to try the throw.

Natural:

NICK: Now I’m gonna be a sucker, and watch your feet. This- Now you’re
just walking in on me man, you have- you have no outer winding pull
here. Jerk me to you. Hoo, there we go, I’m on my tiptoes, what are you
waiting for.

In the discourse below, Horace and Kimmie are having an argument about
the status of their relationship. Almost immediately after Kimmie storms
off, Angel asks her what she was doing in Horace’s room. This is a prime
example of how TV can use WH-questions for “expression of
emotion/opinion” (Kimmie’s line shows that she is confused and upset by
Horace’s aloofness) and to progress the narrative in an exciting way
(Angel’s immediate interest in what Kimmie was doing) (Bednarek, 2014a).

Beauty in Black:

KIMMIE: Look… \[scoffs\] **What**… what the hell am I missing here?

HORACE: Kimmie.

ANGEL: **What** were you doing in there?

KIMMIE: Mind your business.

Based on the overall counts, this also seems to be slightly more common
in comedies than either other group. This matches Quaglio’s finding that
Friends featured highly emotional language, which wh-questions are
certainly very capable of doing (Quaglio).

#### First Person Pronouns

``` r
first_pron <- features |> 
  select(doc_id, f_06_first_person_pronouns) 

first_pron_graph <- first_pron |>
  mutate(doc_id = case_when(str_detect(doc_id, "trn") ~ "natural",
                            str_detect(doc_id, "comedy") ~ "comedy",
                            str_detect(doc_id, "drama") ~ "drama")) |>
  arrange(doc_id)

ggplot(first_pron_graph, aes(x = doc_id, y = f_06_first_person_pronouns, fill = doc_id)) +
  geom_boxplot() +
  labs(x = "Genre", y = "Count of 1st Pers", title = "1st Person Pronouns") +
  theme(legend.position = "none")
```

![](figures_graphs/unnamed-chunk-53-1.png)

First person pronouns are quite a bit more common in comedy and drama
than in natural discourse.

\$f_06_first_person_pronouns \[1\] “i_prp*” ”me_prp*” “us_prp*”
”my_prp*” “we_prp*”\
\[6\] ”our_prp*” “myself_prp*” ”ourselves_prp*”

``` r
first_pers <- parsed_df |>
  #create our groups
  mutate(group = case_when(str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama",
                           str_detect(doc_id, "trn") ~ "natural")) |>
  #detect pronouns 
  filter(str_detect(xpos, "PRP"),
         #detect pronouns
         str_detect(lemma, "\\b(I|i|Me|me|Us|us|My|my|We|we|Our|our|Myself|myself|Ourselves|ourselves)\\b")) |>
  #selects the main columns we want
  select(c(doc_id, sentence_id, sentence, token, lemma, upos, feats))

#normalized count
first_count <- parsed_df |>
  mutate(group = case_when(str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama",
                           str_detect(doc_id, "trn") ~ "natural")) |>
  filter(str_detect(xpos, "PRP"),
         str_detect(lemma, "\\b(I|i|Me|me|Us|us|My|my|We|we|Our|our|Myself|myself|Ourselves|ourselves)\\b")) |>
  group_by(group) |>
  summarise(first_count = n(), .groups = "drop")

first_count <- first_count |>
  left_join(word_counts, by = "group") |>
  mutate(normalized = (first_count / total_words) * 1000)

first_019_last_adults <- first_pers |>
  #filter out only the 3 examples we want
  filter(doc_id == "the_last_of_us_drama" | doc_id == "trn_019" | doc_id == "adults_comedy") 

#count by doc
first_count 
```

    # A tibble: 3 × 4
      group   first_count total_words normalized
      <chr>         <int>       <int>      <dbl>
    1 comedy         8316      147922       56.2
    2 drama         11104      198271       56.0
    3 natural       14544      327604       44.4

``` r
#count of lemma in samples
first_019_last_adults |>
  group_by(doc_id) |>
  count(lemma) |>
  #comparing lemma count by doc_id
  ggplot(aes(x = lemma, y = n, fill = doc_id)) +
  geom_bar(stat = "identity", position = "dodge")
```

![](figures_graphs/unnamed-chunk-54-1.png)

Ok, we can see from these results that the most common pronoun is ‘I’ by
far. Next is ‘we’ with ‘my’ being a sometimes close second. All other
pronouns look surprisingly rare. Starting with drama and comedy, an
explanation for the greater number of first person pronouns can be found
when considering the main topic of TV shows: the characters. TV shows
are largely about the characters they depict. First person pronouns are
a primary way for characters to make observations, statements, and
emotional expressions within the dialogue. ‘We’ is so prominent in this
episode of The Last of Us, for instance, because it is largely about a
couple discussing their lives and their relationship during an
apocalypse.

This scene depicts the characters trying to grapple with what their
lives are going to be like. Bill asks a rhetorical question in 1 as he
believes there is no reason for them to have dinner parties. Frank
replies, redefining his expectation of their life as having friends in 3
and expands on his views in 5 Finally Bill counters again, saying their
lives cannot be that way in 6 and 7 Ultimately, the pronoun ‘we’ has
come to represent their life in a natural, engaging way for the
audience.

The Last of Us:

1 BILL: Are-are **we** hosting formal garden parties now?

2 FRANK: No.

3 FRANK: But **we** are gonna have friends.

4 BILL: Excuse me?

5 FRANK: **We**’re gonna make friends, and **we** will invite them to
visit.

6 BILL: **We** don’t have friends, Frank.

7 BILL: **We** will never have friends because there are no friends to
be had.

Adults:

ANTON: No, you let him pee through your legs?

ISSA: All the time.

ANTON: **We** call it “log fluming” ’cause she’s usually dropping one…

PAUL: Anton, just go downstairs!

The Adults transcript showcases another use of first person pronouns,
that they can also create humor and show the connections between
characters. Here, Anton’s use of ‘we’ is suggesting both that Issa and
Anton are quite close (to be willing to log flume) and creates a
humorous encounter for the audience.

To be clear, natural discourse still uses lots of personal pronouns.
However, they appear to be more intermittent and to be used in more
practical ways like discussing plans for the group, such as below.

Natural:

SPEAKER 1: Are we going to that?

SPEAKER 2: Yes.

While natural discourse is clearly not lacking in personal pronouns, TV
show dialogues have reason to lean more heavily into their use. More
space in TV show dialogue is given to explaining positions and emotions
very explicitly because it is easier for the audience to engage in
(Bednarek, Kozloff). It is also worth noting that first person pronouns
inversely co-occur with narratives as we will see later.

#### Infinitives

``` r
inf <- features |> 
  select(doc_id, f_24_infinitives) 

inf_graph <- inf |>
  mutate(doc_id = case_when(str_detect(doc_id, "trn") ~ "natural",
                            str_detect(doc_id, "comedy") ~ "comedy",
                            str_detect(doc_id, "drama") ~ "drama")) |>
  arrange(doc_id)

ggplot(inf_graph, aes(x = doc_id, y = f_24_infinitives, fill = doc_id)) +
  geom_boxplot() +
  labs(x = "Genre", y = "Count of Infinitives", title = "Infinitives") +
  theme(legend.position = "none")
```

![](figures_graphs/unnamed-chunk-55-1.png)

From the box plot above, we can see that comedy has a very wide spread
in this case. Drama has the highest, followed by comedy, and then
followed by natural discourse. Let’s explore why this is the case.

``` r
#finding all infinitives
infin <- parsed_df |>
  mutate(group = case_when(str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama",
                           str_detect(doc_id, "trn") ~ "natural")) |>
  filter(str_detect(xpos, "^(TO)$"), !is.na(lemma)) |>
  select(c(doc_id, sentence_id, sentence, token, lemma, upos, feats, group))

#raw count
first_count <- parsed_df |>
  mutate(group = case_when(str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama",
                           str_detect(doc_id, "trn") ~ "natural")) |>
  filter(str_detect(xpos, "^(TO)$"), !is.na(lemma)) |>
  select(c(doc_id, sentence_id, sentence, token, lemma, upos, feats, group)) |>
  group_by(group) |>
  summarise(first_count = n(), .groups = "drop")

first_count <- first_count |>
  left_join(word_counts, by = "group") |>
  mutate(normalized = (first_count / total_words) * 1000)

#raw count chart
first_count
```

    # A tibble: 3 × 4
      group   first_count total_words normalized
      <chr>         <int>       <int>      <dbl>
    1 comedy         2212      147922       15.0
    2 drama          3139      198271       15.8
    3 natural        4219      327604       12.9

``` r
#let's try extracting the "to word" expressions. We'll only look at the very common ones, the ones that occurred more than ten times in a document

#graph of most common words following inf
most_common_following <- infin |>
  #extract words after inf
  mutate(full_inf = str_extract(sentence, "to \\w+ ")) |>
  #group by groups
  group_by(group) |>
  #count em
  count(full_inf) |>
  #only keep the values larger than 10
  filter(n > 10) |>
  arrange(desc(n), .by_group = TRUE)

#most common chart
most_common_following
```

    # A tibble: 97 × 3
    # Groups:   group [3]
       group  full_inf       n
       <chr>  <chr>      <int>
     1 comedy  <NA>        749
     2 comedy "to be "     123
     3 comedy "to get "     94
     4 comedy "to do "      62
     5 comedy "to go "      58
     6 comedy "to have "    51
     7 comedy "to see "     50
     8 comedy "to take "    34
     9 comedy "to make "    33
    10 comedy "to tell "    30
    # ℹ 87 more rows

``` r
#graph limiting most common to counts higher than 80 and ignoring NA
most_common_following |>
  filter(n > 80) |>
  filter(!is.na(full_inf)) |>
  ggplot(aes(x = full_inf, y = n, fill = group)) +
  geom_bar(stat = "identity", position = "dodge")
```

![](figures_graphs/unnamed-chunk-56-1.png)

``` r
most_common_preceding <- infin |>
  mutate(full_inf = str_extract(sentence, "\\w+ to")) |>
  group_by(group) |>
  count(full_inf) |>
  filter(n > 10) |>
  arrange(desc(n), .by_group = TRUE)

#most common preceding chart
most_common_preceding
```

    # A tibble: 122 × 3
    # Groups:   group [3]
       group  full_inf        n
       <chr>  <chr>       <int>
     1 comedy <NA>          470
     2 comedy have to       153
     3 comedy want to       131
     4 comedy need to        89
     5 comedy going to       85
     6 comedy you to         61
     7 comedy supposed to    52
     8 comedy like to        51
     9 comedy trying to      50
    10 comedy got to         39
    # ℹ 112 more rows

``` r
most_common_preceding |>
  filter(n > 80) |>
  filter(!is.na(full_inf)) |>
  ggplot(aes(x = full_inf, y = n, fill = group)) +
  geom_bar(stat = "identity", position = "dodge")
```

![](figures_graphs/unnamed-chunk-56-2.png)

``` r
#specific examples
inf_005_ted_percy <- infin |>
  #filter out only the 3 examples we want
  filter(doc_id == "percy_jackson_and_the_olympians_drama" | doc_id == "trn_005" | doc_id == "ted_comedy") 
```

Above we have the counts, followed by the most common word after an
infinitive, followed by the most common word before an infinitive. Note
that these do not account for forms like ‘gotta’ or ‘wanna’. Also, ‘have
to’ would definitely be worth exploring in the future as it seems quite
a bit less common in TV show discourse.

Looking at the normalized column for the first table, we see the same
trend as the graph above. When looking at the most common word before
the infinitive, an interesting pattern emerges for verbs of desire
before an infinitive. The total for ‘want to’ and ‘need to’ reflect the
differences to some extent. Admittedly, this definitely doesn’t explain
the difference and it puts drama higher than comedy without any other
explanation, but it does suggest that at least part of the reason
infinitives are more common in TV show dialogue is because infinitives
are frequently used to express desires, wants, and perspectives in
general.

desire counts: 220 for comedy, 344 for drama, 194 for natural.

``` r
inf_005_ted_percy |>
  filter(str_detect(sentence, "((W|w)ant to)|((N|n)eed to)")) |>
  group_by(doc_id) |>
  count()
```

    # A tibble: 3 × 2
    # Groups:   doc_id [3]
      doc_id                                    n
      <chr>                                 <int>
    1 percy_jackson_and_the_olympians_drama     5
    2 ted_comedy                               13
    3 trn_005                                   2

Infinitives are being used in the drama below in many ways, but in
Percy’s final line on 3, we see an expression of desire. Percy is
expressing that he wants a say in what is going on in the group. This
kind of direct expression of desire is common in drama as it is yet
another tool for expressing character desires.

Percy Jackson:

1 PERCY: I don’t think you should just get **to** decide we don’t vote.

2 ANABETH: I’m sorry **to** hear that.

3 PERCY: Okay. I wan**na** vote on whether you get **to** decide we
don’t vote.

In Ted, we see an even clearer example of the characters expressing
their desires. This clear statement is a reminder to the viewers of what
is happening in the narrative, a way to better understand the characters
internal emotional state, and helps create humor.

Ted:

Oh, hey, can we stop by the video store? I want **to** rent a movie.

You just saw a movie.

Yeah, I know. And now, we got dinosaur fever. We want **to** see more
movies with dinosaurs.

Natural:

SPEAKER 1: I could read you some.

SPEAKER 2: No.

SPEAKER 1: I mean is that allowed?

SPEAKER 2: No I I don’t want **to** hear anything out of a book with,
chapter called heaven and hell.

SPEAKER 1: You don’t.

SPEAKER 2: No.

TRN 005 is an interesting transcript as the speakers are very close and
are having a fairly complex conversation about morality and life. From
this excerpt, we see speaker 2 voice their desire to not hear anything
from speaker 2’s book. This kind of expression of desire does happen,
but it is less common in the selected transcript. These selections could
explain the overall pattern, but it is difficult to say without a more
thorough explanation.

#### Summary

WH-questions, first person pronouns, and infinitives are all linguistic
markers that seem to co-occur more often in a text in order to focus
more on characters and their emotional states. This difference can be
explained by the fact that drama and comedy genres revolve around the
characters and their stories.

As for a difference between genres, we see that characters expressing
their emotions/opinions appear to be generally more common in the comedy
genre. Quaglio explores this in a chapter on emotional language and
demonstrates that Friends contains more emotional language than natural
discourse. This finding does not hold for infinitives, where comedies
have a very wide range of counts. This may indicate the need to explore
more functions infinitives might be serving in the different groups.
Drama otherwise seems to vary more often, suggesting that the emphasis
on emotional expression probably depends on what exactly the drama is
about. Comedies often have a heavy focus on the discourse immediacy
(Qualgio, p. 132) which could also explain some of these differences.

### Narratives

For the last category of narratives, we will explore both past tense and
third person pronouns in conjunction. We want to find text examples of
narratives to explore how they are used relative to each other.

#### Past Tense and Third Person Pronouns

``` r
past_tense <- features |> 
  select(doc_id, f_01_past_tense) 

past_tense_graph <- past_tense |>
  mutate(doc_id = case_when(str_detect(doc_id, "trn") ~ "natural",
                            str_detect(doc_id, "comedy") ~ "comedy",
                            str_detect(doc_id, "drama") ~ "drama")) |>
  arrange(doc_id)

ggplot(past_tense_graph, aes(x = doc_id, y = f_01_past_tense, fill = doc_id)) +
  geom_boxplot() +
  labs(x = "Genre", y = "Count of Past Tense", title = "Past Tense") +
  theme(legend.position = "none")
```

![](figures_graphs/unnamed-chunk-58-1.png)

``` r
third_pers <- features |> 
  select(doc_id, f_08_third_person_pronouns) 

third_pers_graph <- third_pers |>
  mutate(doc_id = case_when(str_detect(doc_id, "trn") ~ "natural",
                            str_detect(doc_id, "comedy") ~ "comedy",
                            str_detect(doc_id, "drama") ~ "drama")) |>
  arrange(doc_id)

ggplot(third_pers_graph, aes(x = doc_id, y = f_08_third_person_pronouns, fill = doc_id)) +
  geom_boxplot() +
  labs(x = "Genre", y = "Count of Third Person Pronouns", title = "Third Person Pronouns") +
  theme(legend.position = "none")
```

![](figures_graphs/unnamed-chunk-58-2.png)

Seeing these two graphs side by side, it seems very clear that there is
a pattern here with narratives being more common in natural discourse.
Intuitively, this might seem opposite of what is expected. After all, if
TV shows are about story telling, shouldn’t there be a lot of
narratives? Let’s take a closer look.

Dictionary words and tags:

    $f_01_past_tense
    [1] "*_vbd"

    $f_08_third_person_pronouns
    [1] "she_prp*"        "he_prp*"         "they_prp*"       "her_prp*"        "him_prp*"       
     [6] "them_prp*"       "his_prp*"        "their_prp*"      "himself_prp*"    "herself_prp*"   
    [11] "themselves_prp*"

Code implementation:

    str_detect()
    str_detect(lemma, "(she|he|they|her|him|them|his|their|himself|herself|themselves)")

     filter(str_detect(xpos, "^W") == T,
           upos != "DET" & lead(dep_rel == "aux"),
          (lag(upos == "PUNCT", default = T) |
              lag(upos == "PUNCT", 2, default = T))) |>

``` r
#finding all past tense verbs that are either preceded or followed by a third person pronoun
past_third_pers <- parsed_df |>
  mutate(group = case_when(str_detect(doc_id, "comedy") ~ "comedy",
                           str_detect(doc_id, "drama") ~ "drama",
                           str_detect(doc_id, "trn") ~ "natural")) |>
  filter(str_detect(xpos, "VBD"),
         !is.na(lemma),
         (lag(xpos == "PRP") & lag(str_detect(lemma, "(she|he|they|her|him|them|his|their|himself|herself|themselves)"))) |
           lead(xpos == "PRP") & lead(str_detect(lemma, "(she|he|they|her|him|them|his|their|himself|herself|themselves)"))
  ) |>
  select(c(doc_id, sentence_id, sentence, token, lemma, upos, feats, group))

#count of sentences with past tense and a third person pronoun
past_third_pers |>
  group_by(group) |>
  count()
```

    # A tibble: 3 × 2
    # Groups:   group [3]
      group       n
      <chr>   <int>
    1 comedy    581
    2 drama     910
    3 natural  3198

``` r
#specific examples
past_third_37_lucifer_scrubs <- past_third_pers |>
  #filter out only the 3 examples we want
  filter(doc_id == "trn_037" | doc_id == "lucifer_drama" | doc_id == "scrubs_2026_comedy") 
```

The above code finds examples of sentences that contain a past tense
verb either followed or preceded by a third person pronoun. It is
convenient to look at these features side by side because past tense and
third person pronouns are strong indicators of narratives in stories.
Since these have been shown by Quaglio to be one of the differences
between TV show discourse and natural discourse, it is worth taking a
close look at. There is a clear disparity here.

Below we see a mini-narrative from the natural discourse. The woman is
sharing a story about when a boy names Willy tried to eat raw tamales.
These kinds of narratives are often far more common in natural discourse
than the comedy genre (Quaglio, p. 132). The speaker mentions Tina and
Willy in the story, but neither of these characters are brought up again
in the conversation. While the story is tangentially related to their
task, it is not clearly related to anything they were talking about.

Natural:

SPEAKER: Tina always makes some tamales? And when Willy was a little
boy, **he saw** that, **she had** a lot of tamales already. Uh, in the
shop, and and in the meat and everything? And **he got** some and, went
out the house? And **they were** not cook.

Our drama example is not a story at all. This episode of Lucifer
contained no clear narratives. Instead, it had some short sentences like
the one below that more served as plot reminders than anything else.

Lucifer:

SPEAKER: Everyone thought **he died** of a heart attack, but Ella
figured out he was murdered.

And lastly, the comedy example does feature a narrative. However, it is
worth noting that the story about the speaker’s past. Related to our
discussion of character focus through clausal coordination, we see that
when narratives do occur, they are connected to Kozloff’s notion of
‘character revelation’ (p. 43). Again, since characters are the focus of
TV shows, when narratives do occur they need to be related to directly
to the characters.

Scrubs:

SPEAKER: Like my dad, when **he told** me my dog, Puddles, had been
“discovered” and was moving to Hollywood. I watched 88 dog films over
the course of 13 years till one day my dad finally admitted that Puddles
had to be put to sleep when **he bit** our neighbor.

Drama and comedy do not have as many of these continued narratives.
Quaglio’s idea of discourse immediacy again comes into play (p. 132). In
comedies (and in drama), the immediate action is the focus. Random
stories that are relatively unconnected to the plot would not fit with
the functional needs of ‘communication of narrative causality’ and
‘enactment of narrative events’ (Kozloff pp. 37-41).

#### Summary

Because comedy and drama generally focus on what the characters are
currently doing and their conversations are more focused one
establishing their internal feelings and perspectives, we do not get the
same quantity of narratives As a result, one key part of dramaticity
could be said to be an increased focus on the characters in the present
moment.

Comedy features even fewer of these. This aligns with Quaglio’s findings
and suggests that narratives of ‘personal revelation’ might be more
common in drama.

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
     [1] RplotterPkg_0.1.5 pseudobibeR_1.3   udpipe_0.8.16     quanteda_4.5.1   
     [5] spacyr_1.4.0      mda.biber_1.0.1   lme4_2.0-6        Matrix_1.7-5     
     [9] corrplot_0.95     lubridate_1.9.5   forcats_1.0.1     stringr_1.6.0    
    [13] dplyr_1.2.1       purrr_1.2.2       readr_2.2.0       tidyr_1.3.2      
    [17] tibble_3.3.1      ggplot2_4.0.3     tidyverse_2.0.0  

    loaded via a namespace (and not attached):
     [1] tidyselect_1.2.1    viridisLite_0.4.3   farver_2.1.2       
     [4] viridis_0.6.5       S7_0.2.2            fastmap_1.2.0      
     [7] digest_0.6.39       timechange_0.4.0    lifecycle_1.0.5    
    [10] magrittr_2.0.5      compiler_4.6.1      rlang_1.3.0        
    [13] tools_4.6.1         utf8_1.2.6          yaml_2.3.12        
    [16] gt_1.4.0            data.table_1.18.6.1 ggsignif_0.6.4     
    [19] knitr_1.51          labeling_0.4.3      stopwords_2.3      
    [22] bit_4.6.0           xml2_1.6.0          RColorBrewer_1.1-3 
    [25] abind_1.4-8         withr_3.0.3         grid_4.6.1         
    [28] ggpubr_1.0.0        scales_1.4.0        MASS_7.3-65        
    [31] cli_3.6.6           rmarkdown_2.31      crayon_1.5.3       
    [34] reformulas_0.4.4    nFactors_2.4.1.2    generics_0.1.4     
    [37] otel_0.2.0          rstudioapi_0.19.0   tzdb_0.5.0         
    [40] minqa_1.2.8         splines_4.6.1       parallel_4.6.1     
    [43] ggplotify_0.1.4     vctrs_0.7.3         yulab.utils_0.2.7  
    [46] boot_1.3-32         carData_3.0-6       jsonlite_2.0.0     
    [49] car_3.1-5           gridGraphics_0.5-1  hms_1.1.4          
    [52] rstatix_1.1.0       bit64_4.8.4         ggrepel_0.9.8      
    [55] Formula_1.2-6       aplpack_1.3.5       glue_1.8.1         
    [58] nloptr_2.2.1        cowplot_1.2.0       stringi_1.8.9      
    [61] gtable_0.3.6        pillar_1.11.1       htmltools_0.5.9    
    [64] R6_2.6.1            tcltk_4.6.1         Rdpack_2.6.6       
    [67] vroom_1.7.1         evaluate_1.0.5      lattice_0.22-9     
    [70] backports_1.5.1     rbibutils_2.4.1     broom_1.0.13       
    [73] Rcpp_1.1.2          fastmatch_1.1-8     gridExtra_2.3.1    
    [76] nlme_3.1-169        xfun_0.60           fs_2.1.0           
    [79] pkgconfig_2.0.3    
