# Extraction of unclassified DNA

For each condition, the query IDs are used to find which unitigs were not classified by MMseqs2. 

# Aggregation of unitigs' p-values

The uncalssified unitigs are then sorted by aggregated p-values first (ascending, smallest p-values first), and then by size (ascending, smallest unitigs for given p-value first). The aggregation of each k-mer p-value for a given unitig into one p-value for the unitig is done using the following formula:

![Cauchy](https://github.com/Louis-MG/META-DIFF/assets/72504982/b43ea338-89c9-4361-898f-f7dabcf03b29)

Where `w_i` is the weight attributed to each k-mer p-value `p_i` (in our calculation, all k-mers, thus p-values, have the same weight).
This test is described by [Liu and Xie](https://doi.org/10.1080%2F01621459.2018.1554485).

# Application of Glmnet