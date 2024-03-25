Kmdiff is a tool that finds k-mers in differential abundance between two conditions (lets say _case_ and _control_). It works in two steps, counting k-mers and applying the statistical test. 

# What is a k-mer ?

K-mers are words of length `k` extracted from a text by sliding a window along consecutive positions in a text. See the figure:

![kmer](https://github.com/Louis-MG/META-DIFF/assets/72504982/758ffe50-36d4-4ffd-b66e-2566127ad4c6)

# Counting k-mers

Read the following publications to understand `kmdiff`:

- [Kmdiff](https://doi.org/10.1093/bioinformatics/btac689)
- [Jellyfish](https://doi.org/10.1093/bioinformatics/btr011)
- [k-mer mapping](https://doi.org/10.7554/elife.32920)

# Statistical test

The hypothesis is that k-mers' counts follow a Poisson law distribution of parameter theta. The theta parameter is supposed to be the same in both conditions:

![hypothesis](https://github.com/Louis-MG/META-DIFF/assets/72504982/a31e67d1-dc21-4719-b160-1955de45cfc5)

Testing if the parameters are not the same is a special case of likelyhood ratio given by the following formula:

![poissonLRT](https://github.com/Louis-MG/META-DIFF/assets/72504982/9f252e12-865d-4c6d-90ee-c7c731b9d036)

The value Lambda follows a Chi square distribution with one degree of freedom. WE can thus apply a test and obtain a p-value. This test is applied to each k-mer with a correction for multiple test (Benjamini-Hochberg).

Two files are produced: `case_kmers.fasta` and `control_kmers.fasta`. They contain k-mers enriched in the case condition or control condition. 
