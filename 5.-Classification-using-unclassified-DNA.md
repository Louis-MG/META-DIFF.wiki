# Extraction of unclassified DNA

For each condition, the query IDs are used to find which unitigs were not classified by MMseqs2. 

# Aggregation of unitigs' p-values

The uncalssified unitigs are then sorted by aggregated p-values first (ascending, smallest p-values first), and then by size (ascending, smallest unitigs for given p-value first). The aggregation of each k-mer p-value for a given unitig into one p-value for the unitig is done using the following formula:

![Cauchy](https://github.com/Louis-MG/META-DIFF/assets/72504982/b43ea338-89c9-4361-898f-f7dabcf03b29)

Where `w_i` is the weight attributed to each k-mer p-value `p_i` (in our calculation, all k-mers, thus p-values, have the same weight).
This test is described by [Liu and Xie](https://doi.org/10.1080%2F01621459.2018.1554485).

# Application of Glmnet

Once the unitigs are sorted, the most differentials (from both conditions) are selected. Each unitig is decomposed into k-mers and the counts in each sample of these k-mers are used to build a matrix. A 10-fold classification of the samples using 75% of the samples to train the models and 25% to test them.

The best result (by accuracy) is given is the file `best_model.txt` with the kappa measure and their respective the standard deviations from the fold-change. The signature (ensemble of k-mers) that yielded the best model is given in the file `matrix.tsv`. A heatmap of the counts with hierarchical clustering of k-mers and samples is also provided (`heatmap.pdf`). E.g.:

![heatmap](https://github.com/Louis-MG/META-DIFF/assets/72504982/13084857-32b4-4568-afe7-e3419409f7d6)


