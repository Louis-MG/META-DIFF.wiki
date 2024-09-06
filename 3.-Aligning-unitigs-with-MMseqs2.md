MMseqs2 is a tool that can among other things align sequences against a database. The module `search` :link: is used in this pipeline.

This step is divided into 4 steps:

1. Building your reference database
2. Building a database with the unitigs
3. Search the unitigs in the reference
4. Convert the results database into a `.m8` file

Steps 1 is yours, steps 2-4 are done by the pipeline.

Format of the `m8` file:
```
query,target,fident,alnlen,mismatch,gapopen,qstart,qend,tstart,tend,evalue,bits,qset
```
A few useful columns (see MMseqs2 documentation for more):
`query`: id of the query, is unique to the sequence _per unitig file_.
`target`: name of the sequence that matches in the reference.
`qset`: name of the source file for the query.

Only the combination of `query` and `qset` is unique. `qset` is used to determine from which condition the alignment is.