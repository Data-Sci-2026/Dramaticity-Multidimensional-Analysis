# Dramaticity: A Multidimensional Analysis of Linguistic Features within TV Show and Natural Discourse

### Introduction

Dialogue created for entertainment, while (usually) meant to sound natural, often takes on an unnatural quality. 
A number of researchers have examined the differences between natural discourse and TV show discourse (Bednarek, Kozloff, Quaglio).
The present study attempts to expand on previous research by identifying the differences which could explain unnatural quality of the variation. 
The term dramaticity has been selected for describing that dimension. 
Dramticity in this study refers specifically to the quality in text which, when present to a great extent, can make a text seem more dramatic, stilted, or contrived.
This study operates under the idea that dramaticity is an underlying dimension of register variation which can be explained by the co-occurence and inverse co-occurence of linguistic features (Biber).
It also operates under the assumption that on average, a dialogue created for TV will rank higher in dramaticity. 
Under these assumptions, it should be possible to compare natural and TV show 

The rest of the study is devoted to discovering what these features are and considering how they explain dramaticity differences between TV discourse and natural discourse.

The following research questions were used to guide this study:

- RQ1: What are the linguistic features that co-vary to distinguish natural discourse from TV show discourse?    

- RQ2: Of these features, which ones can be identified as markers of dramaticity?

- RQ3: How do the genres of comedy and drama differ in terms of these markers?

In answering these research questions, I hope to gain some new understanding of the differences between natural language and TV show discourse.

### Method

Multidimensional analysis is a type of factor analysis. 
This study uses Biber's 1988 study of register as a framework, including borrowing Biber's 67 linguistic features. 
For more information on how a factor analysis works, see the [MDA document](mda.md)

Three group were created in order to complete the multidimensional analysis. 
First, the natural group came from the Santa Barbara Corpus of Spoke American English, which is made up of 60 conversations of individuals across the US.
The transcripts contained time stamps, the speaker names, and the annotated text.
These documents were first cleaned up to leave only the text so that they could be automatically tagged and counted.
Some of the documents had isolated null characters that had to be manually removed as well as annotation comments and misalignments that had to be corrected.
A code function made up of regular expressions were then used to remove the annotations.

Next, comedy and drama groups were created by web scraping transcripts from the website Scraps from the Loft.
This website is an online magazine featuring articles centered on various media entertainment (movies, TV, books, etc).
The site also features transcripts, including TV show transcripts.
From the TV show archive, every transcript which met the guidelines laid out in the [project plan](project_plan.md) was copied into a data frame to record the genre (which was found on wikipedia).
There were only 28 accepted TV shows in the comedy genre, so all of them were used.
Then, 32 of the accepted drama TV shows were randomly selected, resulting in a total of 60 TV show transcripts.
Again, these transcripts were cleaned up so that only the actual dialogue from the characters remained.

All 120 texts were added to a data frame with a unique ID column to distinguish each of them.
In total, the word count of the resulting corpus is composed of roughly 538,000 words. 
In total, the word count for the sixty transcripts is approximately 263,335
The total word count for the sixty transcripts is approximately 275,607	
The R package `pseudobiber` was then used to tag every text. 
The package uses `spaCy` to tag the documents and then R code to count all 67 Biber features normalized per 1000 words.
The R package `mda.biber` was used to [decide on dimensions](mda.md) and then run the MDA.
It was decided after review of the scree plot that 2 dimensions would be the best parameters for running the analysis.
Once the dimensions were calculated, they had to be defined in a qualitative process described at length in the [dramaticity pipeline](dramaticity_pipeline.md)

Finally, I completed a linear regression to see if the scores for each group were significantly different along each dimension.

### Results and Discussion

![Stick plot of Dimension 1 mean scores](figures_graphs/figure-commonmark/unnamed-chunk-23-1.png)

The above stick plot displays the mean scores for each group along dimension 1.
Based on the features which made up dimension 1, the underlying dimension which it is measuring can be described as **Plot/content heavy - Plot/content light**.
The scores for each group on this dimension are not significantly different (p>.05) and account for a very small amount of the variance between the groups (multiple R-squared = .02).

![Stick plot of Dimension 2 mean scores](figures_graphs/figure-commonmark/unnamed-chunk-23-2.png)

Dimension 2, in contrast, is best described as **natural - TV show discourse**. 
Dimension 2 was also found to be an extremely significant determiner for group factor scores (p<.001) and to account for a large amount of the variance (multiple R-squared = .81).
Based on these underlying definitions as well as the results of the linear regression, it was decided to focus entirely on dimension 2 for the rest of the analysis.
This decision is also justified by the fact that dimension 2 better fits our assumption that TV shows in general will include greater dramaticity than natural discourse.
Therefore, the answer to RQ1 is simply all of the features present in dimension 2, seen below. 

Positive Features |Weight | Negative Features | Weight
--|--|--|--
f_59_contractions	|0.9743389|	f_43_type_token	|-0.8381715					
f_67_neg_analytic	|0.8742828	|f_07_second_person_pronouns	|-0.6801257			
f_65_clausal_coordination	|0.7772777	|f_13_wh_question	|-0.5631423			
f_54_modal_predictive	|0.6947505			|f_66_neg_synthetic|	-0.4796694	
f_08_third_person_pronouns|	0.5006190			|f_11_indefinite_pronouns|	-0.4286422
f_61_stranded_preposition	|0.4989287	|f_24_infinitives	|-0.4127683		
f_01_past_tense	|0.4030985			|f_06_first_person_pronouns	|-0.4104860
f_10_demonstrative_pronoun|	0.3941492	|f_16_other_nouns	|-0.4008750		
f_09_pronoun_it	|0.3889476	|f_44_mean_word_length|	-0.3608020
f_38_other_adv_sub	|0.3854133||
f_50_discourse_particles|	0.3705830||

Upon analyzing each feature from dimension 2, the categories below were created to better understand *why* these features higher/lower in a given group.
These groups were formulated by considering past literature and our definition of dramaticity. 
Each of these categories has multiple features associated with it. 
While a feature on its own may not necessarily suggest dramaticity, their co-occurrence in dimension 2 strengthens the idea that they are underlyingly determining differences in register. 

**Interactivity:**

- predictive modals

- clausal coordination

**Character focus:**

- WH-questions

- first person pronouns

- infinitives

**Narratives:**

- third person pronouns 

- past tense

- second person pronouns

- first person pronouns

The rest of the analysis will consider each of the features within these groups as they relate to dramaticity.
In considering these groups, RQ2 and RQ3 will be considered. 

### Interactivity

#### Predictive Modals
![Stick plot of Dimension 2 mean scores](figures_graphs/figure-commonmark/unnamed-chunk-23-2.png)


D1
Residual standard error: 13.98 on 117 degrees of freedom
Multiple R-squared:  0.02187,	Adjusted R-squared:  0.005153 
F-statistic: 1.308 on 2 and 117 DF,  p-value: 0.2742

D2
Multiple R-squared:  0.8193,	Adjusted R-squared:  0.8162 
F-statistic: 265.3 on 2 and 117 DF,  p-value: < 2.2e-16


### Conclusion & Future Directions

### Reflection

### References

Al‐Surmi, M. (2012). Authenticity and TV Shows: A Multidimensional Analysis Perspective. TESOL Quarterly, 46(4), 671–694. https://doi.org/10.1002/tesq.33

Bednarek, M. (2018). Language and Television Series: A Linguistic Approach to TV Dialogue. Cambridge University Press. https://doi.org/10.1017/9781108559553

Bednarek, M. (2014). ‘Who are you and why are you following us?’ Wh-questions and communicative context in television dialogue. In Flowerdew, J., ed., Discourse in Context. London: Bloomsbury Academic, pp. 49–70.

Biber, D. (1988). Variation across speech and writing. Cambridge University Press. 

Kozloff, S. (2000). Overhearing Film Dialogue. Berkeley: University of California Press.10.1525/9780520924024

Quaglio, P. (2009). Television Dialogue: The sitcom Friends vs. natural conversation (1st ed., Vol. 36). John Benjamins Publishing Company. https://doi.org/10.1075/scl.36

