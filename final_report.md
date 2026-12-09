# Dramaticity: A Multidimensional Analysis of Linguistic Features within TV Show and Natural Discourse

## Introduction

Dialogue created for entertainment, while (usually) meant to sound natural, often takes on an unnatural quality. 
The present study expands on previous research into dialogue comparisons by identifying features which vary in quantity within natural and TV show discourse. 
The term dramticity in this study refers to the quality in a discourse which can make it seem more dramatic, stilted, or contrived.

This study operates under the idea that dramaticity is an underlying dimension of register variation which can be explained by the co-occurence and inverse co-occurence of linguistic features (Biber).
Additionally, we assume that on average, a dialogue created for TV will rank higher in dramaticity than a natural discourse.
Under these assumptions, it should be possible to discover specific linguistic features that encapsulate dramatcity by comparing natural and TV show discourses. 
For the present study, this idea is operationalized through Biber's Multi-dimensional analysis.
Note that features is used here in a wide sense.
Any linguistic feature that can be found in a transcript (nothing pureley audio-related) could be explored so long as it is quantifiable and could potentially relate to dramaticity. 

The rest of the study is devoted to uncovering the relevant features and considering how they explain dramaticity differences between TV discourse and natural discourse.
The following research questions were used to guide this study:

- RQ1: What are the linguistic features that co-vary to distinguish natural discourse from TV show discourse?    

- RQ2: Of these features, which ones can be identified as markers of dramaticity?

- RQ3: How do the genres of comedy and drama differ in terms of these markers?

In answering these research questions, I hope to gain some new understanding of the differences between natural language and TV show discourse.
It is possible that dramaticity is an important dimension of variation in spoken discourse as a whole and a continuum on which any two verbal interactions could be compared. 
Gaining insights into the features that co-occur within dramaticity could help us understand the motivations (known or unknown to them) by which script writers create dialogues.
From a discourse perspective it could also lead to insights into strategies used in natural discourse that are outside our awareness or differently motivated when compared with pre-written dialogues. 

## Method

Multidimensional analysis is a type of factor analysis. 
Factor analysis groups together co-occurring and inversely co-occurring variables (features) to characterize underlying dimensions (i.e. formal to informal) of data (text).
This study uses Biber's 1988 study of register as a framework, as well as using Biber's 67 linguistic features as a feature list. 
For more information on how a factor analysis works and on the decisions made for this project related to factor analysis, see the [MDA document](mda.md).

Three group were created in order to complete the multidimensional analysis. 
Text was extracted from these sources in order to count the relevant linguistic features. 
The Santa Barbara Corpus of Spoken American English, which is made up of 60 recordings and transcriptions of conversations taken from across the US, was used for the natural group.
The corpus contains roughly 249,000 words.
This corpus was selected for its wide range of US dialect representation as well as diverse situations (formal, informal, planned, spontaneous).

Next, the comedy and drama groups were created by web scraping transcripts from the website Scraps from the Loft.
This website is an online magazine featuring articles on multiple media types (movies, TV, books, etc).
In the TV shows section, it contains 3,264 completed episode transcripts from 315 different series.
The website does not specify how the transcripts were produced, but one transcript was reviewed and was found to be quite accurate.
Using criteria found in the [project plan](project_plan.md), 28 comedy TV shows (roughly 198,000 words) and 32 drama TV shows (roughly 147,000 words) were selected.
The third available episode was selected from each TV show (not always the first season as first seasons were not always included).

In total, the resulting data frame had 120 texts and a word count of roughly 538,000 words.
The R package `pseudobiber` was then used to tag every text and count Biber's 67 features. 
These feature counts are normalized per 1000 words of text (except for TTR and mean word length).
The R package `mda.biber` was used to decide on the [number of factors](mda.md) to use and then run the MDA.
Normalized feature counts are used to derive factor loadings (measures of how often a feature occurs with other features).
A promax rotation was used for the factor analysis, as recommended by Biber (1988). 
It was decided after review of the scree plot that 2 factors would be the best parameters for running the analysis.
Once the factors were calculated, they had to be defined as dimensions in a qualitative process described at length in the [dramaticity pipeline](dramaticity_pipeline.md).
Two general linear models were completed (one for each dimension) to see how well group membership explains factor loadings.
The dependent variable was factor scores and the independent variable was the group (comedy/drama/natural).
These models helped us understand how well the dimensions actually demonstrate differences between groups based on individual texts' factor scores.

## Results and Discussion

![Stick plot of Dimension 1 mean scores](figures_graphs/unnamed-chunk-24-1.png)

Multiple R-squared = 0.02187; F-statistic = 1.308; p-value >.05

The above stick plot displays the mean dimension scores for each group (every text's dimension score is averaged) along dimension 1 centered around 0.
Positive features on that dimension are represented in purple and negative features in yellow. 
Based on the features which make up dimension 1, the underlying dimension which it is measuring can be described as **Plot/content heavy - Plot/content light**.
This dimension is quite similar to Biber's first dimension, which marks high information density and low interactivty compared with low information density and high interactivity. 
The scores for each group on this dimension are not significantly different (p>.05) and the groups do not account for much of the variation in dimension scores (multiple R-squared = .02).
What this means is that dimension 2 is not measuring our groups (comedy versus drama versus natural) so much as it is measuring some other difference among individual texts within those groups.

![Stick plot of Dimension 2 mean scores](figures_graphs/unnamed-chunk-24-2.png)

Multiple R-squared = 0.8193; F-statistic = 265.3; p-value < .001

Dimension 2, in contrast, is best described as **informal/vague with narratives to formal/clear and discourse immediate**. 
I have argued in the analysis that, based on previous work with TV show discourse compared to natural discourse this essentially represents **natural discourse to TV show discourse**.
Dimension 2 was found to have a much clearer relationship between group category and dimension scores (p<.001) and to account for a large amount of the variation in dimension scores (multiple R-squared = .81).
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

Upon analyzing each feature from dimension 2, three categories were created to better understand *why* these features are higher/lower in a given group.
These categories were formulated by considering past literature and our definition of dramaticity. 
Each category has multiple features associated with it. 
While a feature (or category) on its own may not necessarily suggest dramaticity, their co-occurrence in dimension 2 strengthens the idea that they are underlyingly determining differences in register. 
By including these categories, we will be able to explore functional differences between our groups more easily. 

The rest of the analysis will consider each category as it relates to dramaticity in order to answer RQ2.
Throughout this exploration, RQ3 will also be considered. 
For specific excerpts from texts and examples of the features described, see the Analysis section of the [dramaticity pipeline](dramaticity_pipeline.md)
For an explanation of particular features, see the [Biber Features document](biber_features.md). 

### Interactivity

Interactivity is generally associated with spoken discourse rather than written discourse.
What we are considering here is the degree and nature of the interactivity within our groups.
Interactivity was an important characteristic for defining dimensions 1 and 2.

#### Predictive Modals

![Predictive Modal Counts by Group](figures_graphs/unnamed-chunk-42-1.png)

Note that the above box plot (and those below) displays the normalized counts for each text within the three groups. 
Predictive Modals, which are modals like those seen in the graph below, are significantly more common in the natural group. 
While modals have been considered by other authors, predictive modals have never been discussed to my knowledge.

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

This feature has been found to suggest a more interactive discourse (Biber, 106).
More specifically, they are often used as a method to easily add new information in fluid spoken conversation.
Its lower presence in TV shows suggests that TV show dialogue adds information in a more pre-planned way. 
Most likely, in trying to make conversations more understandable and dynamic, TV shows do not include as many coordinated clauses.
There is not a noticeable difference between drama and comedy in terms of clausal coordination counts.

#### Summary 

While TV show discourse has been found to be *more* interactive than natural discourse in the past, our findings suggest that it may depend on the manner of interaction and the particular strategies involved (Quaglio 2009).
Natural discourse utilizes specific strategies that TV show discourse may opt out of in order to heighten the excitement of a dialogue or make the information more clear (Bednarek 2018).
One aspect of dramaticity, then, comes from a less fragmented more succinct dialogue.

## Character Focus and Emotional Revelation

Many features revolve around the fact that TV shows have to find a way to use dialogue to communicate characters inner emotions.
The focus on characters and the need to have them express themselves leads to some unusual proportions for the following features. 

#### WH-Questions

![WH-Question Counts by Group](figures_graphs/unnamed-chunk-50-1.png)

WH-questions are found at a much higher rate in both of the TV show groups.
WH-questions have been found to be one of the most salient feature differences between TV show and natural discourse (Kozloff 2000; Bednarek 2014; Bednarek 2018)

WH-questions serve multiple useful purposes in TV show.
They can explain and advance the plot, create tension between characters, reveal inner thoughts and emotions and create heightened dramatic content (Bednarek 2014).
Therefore, it is not surprising that this is a significant marker of dramaticity. 
Comedy seems to use them more consistently and at a higher rate, which aligns with findings by Quaglio (2009).

#### First Person Pronouns

![First Person Pronoun Counts by Group](figures_graphs/unnamed-chunk-53-1.png)

First person pronouns are found to be more common in TV show discourse.
While these are not discussed directly in the literature, an emphasis on the characters has been noted (Kozloff 2000; Bednarek 2018).
High use of first person pronouns indicates that characters are talking about themselves more often. 
It is perhaps obvious that since characters are the central focus of narratives, they will likely talk about themselves more than individuals in a natural discourse.
In many instances, these first person pronouns are a tool to express a characters inner emotions or their evaluation of a situation for the group.
Both genres use first person pronouns in very similar rates.

#### Summary

In summary, many linguistic features of dramaticity co-occur to create a focus on the characters and their emtotions. 
Quaglio finds that emotional language is one of the key differences between the language of the TV show Friends and natural discourse (Quaglio 2009).
While many strong features of emotion (suasive verbs, adjectives, emphatics) are not present on dimension 2, we do see more subtle indications that dialogue is being warped slightly to fit the needs of the writers.
Based on these findings, we can also suggest that these more removed features are more robust than direct indicators of character focus and emotional language.

## Narratives

Biber finds that past tense and third person pronouns co-occur (and inversely co-occur with first and second person pronouns) to indicate narratives.
Highly narratives texts such as novels would still be significantly more narrative than any spoke discourse.
However, by comparing the rates of these devices in dialogue, we can get a sense of another important feature of dramaticity. 

#### Third Person Pronouns and Past Tense

![Stick plot of Dimension 2 mean scores](figures_graphs/unnamed-chunk-57-1.png)
![Stick plot of Dimension 2 mean scores](figures_graphs/unnamed-chunk-57-2.png)

The amount of narratives in a discourse is another extremely salient difference for our groups. 
Quaglio uses the idea of discourse immediacy to explain the relative lack of narratives in the sitcom Friends (Quaglio 2009).
Discourse immediacy is the extent to which a discourse is focused on the current happenings.
In a TV show, the present plot or happenings almost always take precedence.
It seems that comedies are particularly low in terms of the amount of narratives they depict.
This may be because drama utilizes narratives as a chance to reveal a characters past in a dramatic way. 
These 'story-telling monologues' occurred in multiple drama TV show episodes sampled here.
It is worth noting the natural texts have a very wide spread here, suggesting that some forms of natural discourse do not feature as many narratives either.

#### Summary

While a lack of narratives may not be as obviously related to making a discourse seem 'stilted' or 'fake', a high degree of discourse immediacy could be noticeable.
In natural conversations, based on observations of the present corpus, participants are often more likely to shift to new topics and digress from the main conversation than not.
It is possible that narratives are just one easy measurement of the tendency for natural conversation to 'wander' while TV show discourse is more tightly strong and sequential.

### Discussion Summary

These features, given that they have been repeatedly found to be significant, should not be ignored.
But some new findings from this analysis, namely predictive modals, warent a deeper look. 

## Conclusion

### Limitations

The documents used for the present study, particularly the TV show transcripts, were not selected as carefully as they should have been.
Only one transcript was checked for accuracy and the genres were taken from wikipedia sites which may be unreliable.
And, while a broad range of circumstances was in part desired, some of these inclusions may have created outliers which obfuscated the dramaticity results.
These problems could be fixed relatively easily within the same pipeline given more time to carefully review the documents.

### Future Directions

There are a number of promising future directions for the present study.
Perhaps the most promising is an expansion of the feature list, for which the present study took a restricted, exploratory approach. 
Previous literature has included features such as expletives, specific literary features (metaphor, pun), and semi modals to name a few.
Some would be easier to implement into the current pipeline than others, but with dictionaries and code most of these should be identifiable with some level of accuracy. 

### Final Thoughts

TV shows have to cater to an additional interlocutor (the audience) who is not able to interact directly in the discourse (Kozloff).
Additionally, TV shows want to be exciting, interesting, and bold.
Natural conversations do not usually have these requirements and generally speaking are engaged in for more practical purposes.
However, dramaticity is a spectrum. 
For that reason, there is not a perfect dividing line between TV and natural discourse. 
To the contrary, these groups move between each other and share characteristics depending on the particular needs of the interaction. 
Just as no TV show is quite the same, no conversation, real or constructed, is quite the same.
By identifying those features that characterize a conversation, we can understand the intersection between textual features and functional motivation better.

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

