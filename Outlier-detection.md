## Input distribution
The genome-wide distribution of non-zero counts 

##Fitting

Lambda is computed as mean of the distribution and fitted to Poisson 

##Outlier detection 
Counts are considered as outliers if the probability of them coming from Poisson distribution with the given lambda is 0 (or user supplied value). 

##Down-sampling 
Counts more than the non-outlier upper boundary are down-sampled to that boundary value 

##Reporting
Down-sampled counts are written to the outputs_df.txt file in the counts directory 