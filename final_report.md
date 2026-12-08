# Dramaticity: A Multidimensional Analysis of Linguistic Features within TV Show and Natural Discourse

## Introduction

Dialogue created for entertainment, while (usually) meant to sound natural, often takes on an unnatural quality. 
A number of researchers have examined the differences between natural discourse and TV show discourse (Bednarek, Kozloff, Quaglio).
The present study attempts to expand on previous research in identifying the dimensions. 
The term dramaticity has been selected for describing that dimension. 
Dramticity in this study refers specifically to the quality in a discourse which, when present to a great extent, can make said discourse seem more dramatic, stilted, or contrived.
This study operates under the idea that dramaticity is an underlying dimension of register variation which can be explained by the co-occurence and inverse co-occurence of linguistic features (Biber).
It also operates under the assumption that on average, a dialogue created for TV will rank higher in dramaticity. 
Under these assumptions, it should be possible to discover specific linguistic features that predict dramatcity by comparing natural and TV show discourses. 
Note that features is used here in a wide sense, as any quantifiable linguistic feature.
So long as the feature is theoretically motivated in some way, it could be included on the list of features. 


The rest of the study is devoted to uncovering the relevant features are and considering how they explain dramaticity differences between TV discourse and natural discourse.
The following research questions were used to guide this study:

- RQ1: What are the linguistic features that co-vary to distinguish natural discourse from TV show discourse?    

- RQ2: Of these features, which ones can be identified as markers of dramaticity?

- RQ3: How do the genres of comedy and drama differ in terms of these markers?

In answering these research questions, I hope to gain some new understanding of the differences between natural language and TV show discourse.
It is possible that dramaticity is an important dimension of variation in spoken discourse. 
Gaining insights into the features that co-occur within dramaticity can help us understand how script writers intentionally or unintentionally create dialogues.
From a discourse perspective, it could also lead to insights into strategies used in natural discourse that are outside our awareness or differently motivated when compared with pre-written dialogues. 
 
## Method

Multidimensional analysis is a type of factor analysis. 
Factor analysis groups co-occurring and inversely co-occurring variables (words) to characterize underlying dimensions (i.e. formal to informal) of data (text).
This study uses Biber's 1988 study of register as a framework, including using Biber's 67 linguistic features. 
For more information on how a factor analysis works and on the decisions made for this project related to factor analysis, see the [MDA document](mda.md).

Three group were created in order to complete the multidimensional analysis. 
Text was extracted from these sources in order to count the relevant linguistic features. 
The Santa Barbara Corpus of Spoke American English, which is made up of 60 recordings and transcriptions of individuals across the US, was used for the natural group.
The corpus contains roughly 249,000 words.
This corpus was selected for its wide range of US dialect representation as well as diverse situations (formal, informal, planned, spontaneous).

Next, the comedy and drama groups were created by web scraping transcripts from the website Scraps from the Loft.
This website is an online magazine featuring articles centered on various media entertainment (movies, TV, books, etc).
In the TV shows section, it contains 3,264 completed episode transcripts from 315 different series.
The website does not specify how the transcripts were produced, but one transcript was reviewed and was found to be quite accurate.
Using criteria found in the [project plan](project_plan.md), 28 comedy TV shows (roughly 198,000 words) and 32 drama TV shows (roughly 147,000 words) were selected.
The third available episode was selected from each TV show (not always the first season as first seasons were not always included).

All 120 texts were added to a data frame with a unique ID column to distinguish each of them.
In total, the word count of the resulting corpus is composed of roughly 538,000 words.
The R package `pseudobiber` was then used to tag every text and count Biber's 67 features. 
The R package `mda.biber` was used to [decide on dimensions](mda.md) and then run the MDA.
A promax rotation was used for the factor analysis, as recommended by Biber (1988). 
It was decided after review of the scree plot that 2 dimensions would be the best parameters for running the analysis.
Once the factors were calculated, they had to be defined as dimensions in a qualitative process described at length in the [dramaticity pipeline](dramaticity_pipeline.md)
Finally, I completed two general linear models to see how well group membership explains factor loadings.
The dependent variable was factor scores and the independent variable was the group (comedy/drama/natural).
This will help us understand how well the dimensions actually demonstrate differences between groups versus between individual texts.

## Results and Discussion

![Stick plot of Dimension 1 mean scores](figures_graphs/unnamed-chunk-24-1.png)
Multiple R-squared = 0.02187; F-statistic = 1.308; p-value >.05

The above stick plot displays the factor scores for each group along dimension 1 centered around 0.
Based on the features which made up dimension 1, the underlying dimension which it is measuring can be described as **Plot/content heavy - Plot/content light**.
This dimension is quite similar to Biber's first dimension which marks high information density and low interactivty compared with low information density and high interactivity. 
The scores for each group on this dimension are not significantly different (p>.05) and account for a very small amount of the variance between the groups (multiple R-squared = .02).

![Stick plot of Dimension 2 mean scores](figures_graphs/unnamed-chunk-24-2.png)
Multiple R-squared = 0.8193; F-statistic = 265.3; p-value < .001

Dimension 2, in contrast, is best described as **informal/vague with narratives to formal/clear and discourse immediate**. 
I have argued in the analysis that, based on previous work with TV show discourse compared to natural discourse this essentially represents **natural discourse to TV show discourse**.
Dimension 2 was found to have a much clearer relationship between group category and factor scores (p<.001) and to account for a large amount of the variance (multiple R-squared = .81).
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

Upon analyzing each feature from dimension 2, three categories were created to better understand *why* these features higher/lower in a given group.
These categories were formulated by considering past literature and our definition of dramaticity. 
Each of category has multiple features associated with it. 
While a feature on its own may not necessarily suggest dramaticity, their co-occurrence in dimension 2 strengthens the idea that they are underlyingly determining differences in register. 
These categories have been included for two reasons.
First, dramaticity shifts for a number of reasons.
By including these categories, we are able to explore those reasons somewhat independently (although they ultimately work in tandem)
Second, previous research frequently uses such groups rather than individual features, so it will be easier to make comparisons with past studies. 

The rest of the analysis will consider each of the features within these groups as they relate to dramaticity in order to answer RQ2.
Throughout this exploration, RQ3 will also be considered. 
For specific excerpts and examples of the features described, see the Analysis section of the [dramaticity pipeline](dramaticity_pipeline.md)

### Interactivity

Interactivity is associated with spoken discourse rather than written discourse.
What we are considering here is the degree and nature of the interactivity.
Interactivity was an important motivation for defining dimensions 1 and 2.
It is not only a key category discussed by other researchers in dramaticity-related studies (Quaglio, Bednarek, Al-Surmi), but also for register comparisons of English texts at large (Biber).

#### Predictive Modals

![Predictive Modal Counts by Group](figures_graphs/unnamed-chunk-42-1.png)

Note that the above box plot (and those below) displays the counts for each text within the three groups. 
Predictive Modals, which are modals like those seen in the graph below, are significantly more common in the natural group. 
While modals have been considered by other authors, predictive modals have never been discussed to my knowledge.

![Lemma Counts by Group](figures_graphs/unnamed-chunk-44-1.png)

In looking at a count of the most common predictive modals, we can see that both 'will' and 'would' are quite common.
It seems that these modals are used more often in our natural group as an argumentative strategy. 
'Would' and 'will are often used to make assertions.
This suggests that the manner of interaction when it comes to arguments is being represented differently in TV show discourse.
Through a lengthy micro analysis, a firm answer could be discerned. 
It is possible that TV shows prefer more explicit methods of assertion making and argumentation, perhaps choosing to omit modals all together.
This could make arguments in TV clearer for the audience.
There does not seem to be much difference for this feature between the drama and comedy genres. 

#### Clausal Coordination

![Clausal Coordination Counts by Group](figures_graphs/unnamed-chunk-46-1.png)

Clausal coordination is also more common in the natural group.
This form has not been considered much in previous literature.

![Lemma Counts by Sampled Group](figures_graphs/unnamed-chunk-48-1.png)

Within our sampled transcripts, we see that 'and' and 'but' are the most common joiners of for clausal coordination.
This feature has been found to suggest a more interactive discourse (Biber, 106).
If that is the case, these higher rates suggest that TV discourses may often be less interactive.
Though more likely, we are simply seeing
There is not a noticeable difference between drama and comedy in terms of clausal coordination counts.

#### Summary 

While TV show discourse has been found to be *more* interactive than natural discourse in the past, our findings suggest that it may depend on the manner of interaction and the particular strategies involved (Quaglio 2009).
Natural discourse utilizes specific strategies that TV show discourse may opt out of in order to heighten the excitement of a dialogue or make the information more clear (Quaglio 2009; Bednarek 2018)

## Character Focus and Emotional Revelation

#### WH-Questions

![WH-Question Counts by Group](figures_graphs/unnamed-chunk-49-1.png)

WH-questions are found at a much higher rate in both of the TV show groups.
WH-questions have been found to be one of the most salient feature differences between TV show and natural discourse (Kozloff 2000; Bednarek 2014; Bednarek 2018)

![Lemma Counts by Sampled Group](figures_graphs/unnamed-chunk-51-1.png)

'What' is by far the most common word for leading a WH question based on our example transcripts.
Bednarek also found high rates of 'what in her 2014 study (Bednarek).
WH-questions serve multiple useful purposes in TV show.
They can explain and advance the plot, create tension between characters, reveal inner thoughts and emotions and create heightened dramatic content (Bednarek 2014).
Therefore, it is not surprising that this is a significant marker of dramaticity. 
Comedy also seems to use them more consistently and at a higher rate, which aligns with findings by Quaglio (2009).

#### First Person Pronouns

![First Person Pronoun Counts by Group](figures_graphs/unnamed-chunk-52-1.png)

First person pronouns are found to be more common in TV show discourse.
While they are not discussed directly in the literature, an emphasis on the characters has been emphasized (Kozloff 2000; Bednarek 2014).
High use of first person pronouns suggests that characters in TV shows are more often discussing themselves in some form.
It is perhaps obvious that since characters are the central focus of narratives, they will likely talk about themselves more than individuals in a natural discourse.
In many instances, these first person pronouns are a tool to express a characters inner emotions or their evaluation of a situation.
Both genres use first person pronouns in very similar rates.

#### Summary

In summary, many linguistic features of dramaticity co-occur to create a focus on the characters and their emtotions. 
Quaglio finds that emotional language is one of the key differences between the language of the TV show Friends and natural discourse (Quaglio 2009).
While many strong features of emotion (suasive verbs, adjectives, emphatics) are not present on dimension 2, this is doubtless still an important difference for understanding dramaticity. 

## Narratives

#### Third Person Pronouns and Past Tense

![Stick plot of Dimension 2 mean scores](figures_graphs/unnamed-chunk-57-1.png)
![Stick plot of Dimension 2 mean scores](figures_graphs/unnamed-chunk-57-2.png)

Third Person pronouns and past tense are being considered together because they are strongly associated with narratives (Biber 1988; Quaglio 2009; Bednarek 2018).
The amount of narratives in a discourse is another extremely salient difference for our groups. 
Quaglio uses the idea of discourse immediacy to explain this (Quaglio 2009).
Discourse immediacy is the extent to which a discourse is focused on the current happenings.
In a TV show, the present plot or happenings almost always take precedence.
Two of Kozloff's functional differences between movie discourse and natural discourse- communication of narrative causality and enactment of narrative events- relate to this important difference.
So, one very important predictor of dramaticity is the amount of narratives that occur. 

#### Summary

It is worth noting that second person pronouns and first person pronouns inversely co-occurring strengthens the category of narratives.
Biber's second dimension is also a narrative dimension, and these features are distributed in exactly the same way.
While a lack of narratives may not be as obviously related to making a discourse seem 'stilted' or 'fake', a high degree of discourse immediacy is at least rarer for natural conversations.
In natural conversations, based on observations of the present corpus, participants are often more likely to shift to new topics than not.

## Conclusion

### Limitations

The documents used for the present study, particularly the TV show transcripts, were not selected as carefully as they should have been.
Only one transcript was checked for accuracy and the genres were taken from wikipedia sites which may be unreliable.
And, while a broad range of circumstances was in part desired, some of these inclusions may have created outliers which obfuscated the dramaticity results.
Additionally, there was not a sufficient number of text samples for a proper MDA (Biber recommends five times more texts than features).
All of these problems could be fixed relatively easily within the same pipeline given more time to carefully review the documents.

### Future Directions

There are a number of promising future directions for the present study.
Perhaps the most promising is an expansion of the feature list, for which the present study took a restricted, exploratory approach. 
Previous literature has included features such as expletives, specific literary features (metaphor, pun), and semi modals to name a few.
Some would be easier to implement into the current pipeline than others, but with dictionaries and code most of these should be identifiable with some level of accuracy. 
In addition, including more groups among both TV shows and natural discourse could help us understand the boundaries of dramaticity.
For example, if we created one group of natural discourses of speakers familiar with on another and another group where the speakers are not familiar with one another, this may lead to some imporant findings. 

### Final Thoughts

While dramaticity is a nebulous characterization, a consideration of concrete features has helped to ground it somewhat.
TV shows and natural language have different functional purposes, so it makes sense that TV show discourse sounds quite different (Kozloff 2000; Bednarek 2018).
What these differences are, exactly, can be described along a continuum of co-occuring features. 
However, it is much more of a challenge to explain which of these features actually make a difference in how a discourse is perceived.

Many findings in this analysis echo previous understandings.
These features, given that they have been repeatedly found to be significant, should not be ignored.
But some new findings from this analysis, namely predictive modals, warrent a deeper look. 

## Reflection

The completion of this project was not without challenges. 
Most notably, the process of preparing and cleaning the Santa Barbara Corpus for this analysis had to be reconsidered multiple times as new problems popped up.
Corruption of certain documents, differences in annotations, and typos were all pervasive.
Simplifying the process of cleaning ended up being the solution, and in retrospect would have saved substantial time.
Additionally, there were some difficulties in working out what package to use for tagging and counting the documents.
Originally, a step was implemented using python code, but luckily this was able to be simplified with an R package. 
Lastly, it was quite time consuming to replicate the `mda.biber` code in order to extract useful samples for the final analysis.
If not for very clear code documentation, it likely would have been impossible.
All of it was worth the effort in the name of completing the project. 

## References

Al‐Surmi, M. (2012). Authenticity and TV Shows: A Multidimensional Analysis Perspective. TESOL Quarterly, 46(4), 671–694. https://doi.org/10.1002/tesq.33

Bednarek, M. (2014). ‘Who are you and why are you following us?’ Wh-questions and communicative context in television dialogue. In Flowerdew, J., ed., Discourse in Context. London: Bloomsbury Academic, pp. 49–70.

Bednarek, M. (2018). Language and Television Series: A Linguistic Approach to TV Dialogue. Cambridge University Press. https://doi.org/10.1017/9781108559553

Biber, D. (1988). Variation across speech and writing. Cambridge University Press. 

Kozloff, S. (2000). Overhearing Film Dialogue. Berkeley: University of California Press.10.1525/9780520924024

Quaglio, P. (2009). Television Dialogue: The sitcom Friends vs. natural conversation (1st ed., Vol. 36). John Benjamins Publishing Company. https://doi.org/10.1075/scl.36

