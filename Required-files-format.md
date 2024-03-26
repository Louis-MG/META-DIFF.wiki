# Kmdiff fof

The file must be tab-separated, with _controls first_:
```
control1: /path/to/control1_read1.fastq ; /path/to/control1_read2.fastq
control2: /path/to/control2_read1.fastq ; /path/to/control2_read2.fastq
control3: /path/to/control3_SE.fastq
case1: /path/to/case1_read1.fastq ; /path/to/case1_read2.fastq
case2: /path/to/case2_read1.fastq ; /path/to/case2_read2.fastq
case3: path/to/case3_SE.fastq
```

It can contain single-ends as well as paired-ends.

# Snakemake config

In this config file, you can change several parameters: 
- the number of `threads`
- minimum size of unitigs to try to find a gene in its sequence.
- max memory used by Bcalm2 (in Mo)

You can also change the names of the conditions you experiment with for the run:
```snakemake
condition:
    - acne
    - healthy
```
Or change the paths, were the databases are and were the results will be. :exclamation: It is important that you give _absolute_ paths and use double quotes `"` :exclamation:.

# Sequence to organism

This file is essential to build the summary of alignments. Each sequence of a genome (scaffold, contig, plasmid) present in the MMseqs2 database must be linked to the name of the genome in the detailed version, and to the name of the species in the simple version. E.g.:
```
# simple:
>AC_000001.1    Ovine adenovirus
>AC_000002.1    Bovine adenovirus
>AC_000003.1    Canine adenovirus
>AC_000004.1    Duck adenovirus
>AC_000005.1    Human mastadenovirus
>AC_000006.1    Human adenovirus
>AC_000007.1    Human adenovirus
>AC_000008.1    Human adenovirus
>AC_000009.1    Porcine adenovirus
>AC_000010.1    Simian adenovirus
# detailed:
>AC_000010.1    Simian adenovirus 21, complete genome
>AC_000003.1    Canine adenovirus 1, complete genome
>AC_000008.1    Human adenovirus 5, complete genome
>AC_000006.1    Human adenovirus D, complete genome
>AC_000007.1    Human adenovirus 2, complete genome
>AC_000005.1    Human mastadenovirus A, complete genome
>AC_000002.1    Bovine adenovirus B, complete genome
>AC_000001.1    Ovine adenovirus A, complete genome
>AC_000009.1    Porcine adenovirus C, complete genome
>AC_000004.1    Duck adenovirus A, complete genome
```
How precise and/or global you want to go is up to you, but each sequence in your database must have a corresponding value.