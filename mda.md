# Mutli-Dimensional Analysis

This document serves as an explanation of the fundamentals of Multidimensional Analysis. 
Additionally, this is a place to discuss particularly important decisions related to the MDA made throughout the process that will be necessary for any similar project. 
Note that this explanation is still quite simplified.
For a full explanation of an MDA, see Biber's work referenced below.

### What is a dimension? 

Dimensions are descriptions of text that are "continuums of variation" (p. 9)
For example, the present project is looking at the continuum of undramatic to dramatic. 
Any text could be placed on this continuum. 
A dimension can also be a linguistic feature, such as "verbal to nominal" (p. 12).
But for a multidimensional analysis, these smaller linguistic features are grouped together in order to define larger dimensions. 
The underlying idea here is that when linguistic features co-occur, that co-occurrence is caused by some underlying dimension. 
For instance, if the number of pronouns in a document seems to co-occur with simple clauses, we could say that they are part of an underlying dimension of formal-informal. (p. 11)

### Factor Analysis

In order to identify dimensions quantitatively, factor analysis is used. 
Factors represent "an area of high shared variance in the data, a grouping of linguistic features that co-occur with a high frequency" (p. 79).
Once a factor is identified, it can then be defined as a dimension. 

#### Factor Loadings

Factor loadings are the scores of particular features within a factor.
These are determined by counting the number of occurrences for the feature list, normalizing those counts (per 1000 words), and finding the shared variance between all of them.
The size of the positive loading is equivalent to the size of correlation with other positive features, telling us how much these features occur together.
Therefore feature loadings close to 1 indicate a high presence in the factor and will frequently occur with other positive features while loadings close to -1 indicate inverse co-occurrence with positive features (p. 80).

### Dimension Scores

Dimension scores are a measure of where a particular text lies on a dimension. 
These are derived from all of the factor loadings for that text. 
These allow us to compare texts (and groups of texts) along a dimension to better understand how they compare. 

### Creating a Features List

For the present study, we are comparing two texts which should be relatively similar in terms of linguistic features.
TV show transcripts are meant to simulate real conversations.
TV show and natural discourses are both in the register of spoken language (as opposed to written) and they are both less likely to be particularly formal (overall). 
However, there are significant differences between these two types of dialogue. 
For the present MDA, the difference focused on is dramaticity. 
In order to accomplish this, we need to decide on a list of linguistic features that might influence how 'dramatic' a text sounds. 
Fortunately, Biber has already come up with a very useful list of 67 features that defines multiple dimensions across English texts.

### Deciding on the number of factors

While much of the practical advice is 'baked in' to the packages we are using, it is still important to understand what is happening behind the curtain. 
A principal factor analysis goes through all of the features and finds the largest possible grouping of shared variance (factors).
A scree plot is a useful tool for visualizing this distribution. 
The plot displays eigenvalues, which are "indices of the amount of variance accounted for by each factor." (p. 82)
Basically, we want to create an ideal grouping of feature weights such that the most informative factors can be realized.
In creating too many dimensions (including 'scree'), we risk creating 'poor' dimensions that do not say much about the underlying texts.
Biber recommends a larger factor set if deciding between a smaller and larger set (p. 84). 
Once the factors are decided, factor rotation is performed. 
The packages used in this analysis automatically use a 'promax' rotation, which is recommended when working with texts. 
Rotation simplifies the features present in a factor making each factor easier to interpret. 

### Defining a Dimension

Once the features that co-occur have been determined, that is simply the beginning. 
In order to justify arguing these features as evidence of dramaticity differences, we need to take a closer look.
As Biber says, "any interpretations need to be verified and refined by analysis of the co-occurring features in particular texts" (p. 19).
To that end, looking at both graphical displays *and* the samples of the features in question can be used to get a better grasp of the dimensions. 
The point of the dimension is that there is some underlying difference between the texts (p. 91). 
The trick is justifying these differences. 
For the present study, this is completed in the [Dramaticity pipeline](dramaticity_pipeline.md).
Once that is done, micro analyses of the texts involved can help to further understand the dimension.

### Other Dramaticity-related MDA studies

For additional descriptions of how an MDA can be performed to consider differences in TV versus natural discourse, see Al-Surmi 2012 and Quaglio 2009.
Note that these studies are simply using Biber's predetermined dimensions and computing dimension scores for texts on those dimensions.
The present study differs substantially in that it is running a full MDA. 
Regardless, the analysis of dimension score comparisons and their application to understanding draticity differences is highly applicable to the current study and served as an inspiration for this project.

### References

Al‐Surmi, M. (2012). Authenticity and TV Shows: A Multidimensional Analysis Perspective. TESOL Quarterly, 46(4), 671–694. https://doi.org/10.1002/tesq.33

Biber, D. (1988). Variation across speech and writing. Cambridge University Press. 

Quaglio, P. (2009). Television Dialogue: The sitcom Friends vs. natural conversation (1st ed., Vol. 36). John Benjamins Publishing Company. https://doi.org/10.1075/scl.36

