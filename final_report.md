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

The following research questions were used to guide this study. 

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
The R package `mda.biber` was used to [decide on dimensions](mda.md) and then run the mutlidimensional analysis.

Finally, I completed a linear regression to see if the scores for each group were significantly different along each dimension.

### Results and Interpreting Dimensions

The first step after getting the results of a multidimensional analysis is to interpret the dimensions.
A full account of this process can be found in the [dramaticity pipeline](dramaticity_pipeline.md) under Defining Dimensions.



### Discussion

### Conclusion & Future Directions

### References