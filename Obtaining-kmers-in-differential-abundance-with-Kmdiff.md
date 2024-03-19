Kmdiff is a tool that finds kmers in differential abundance between two conditions (lets say _case_ and _control_). It works in two steps, counting kmers and applying the statistical test. 

# Counting kmers

kmdiff uses the method of Jellyfish to count kmers. read the following publication to understand it:

- Kmdiff
- autre

# Statistical test

The hypothesis is that kmers' counts follow a Poisson law distribution of parameter theta. The theta parameter is supposed to be the same in both conditions:

![hypothesis](https://github.com/Louis-MG/META-DIFF/assets/72504982/a31e67d1-dc21-4719-b160-1955de45cfc5)

Testing if the parameters are not the same is a special case of likelyhood ratio given by the following formula:

![poissonLRT](https://github.com/Louis-MG/META-DIFF/assets/72504982/9f252e12-865d-4c6d-90ee-c7c731b9d036)

The value Lambda follows a Chi square distribution with one degree of freedom. WE can thus apply a test and obtain a p-value. This test is applied to each kmer with a correction for multiple test (benjamini).

Two files are produced: `case_kmers.fasta` and `control_kmers.fasta`. They contain kmers enriched in the case condition or control condition. 
