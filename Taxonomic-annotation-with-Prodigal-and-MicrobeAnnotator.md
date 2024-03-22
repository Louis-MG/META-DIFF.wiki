# Filter by size

Unitigs have various sizes. Some will be too short to try to find gene sequences. Thus, a filter on the size is necessary. You can use seqkit:

```bash
seqkit seq --min-length 1000 case_kmers.unitigs.fa > case_unitigs.1000.fa
```
The mean size of a bacterial gene is 1000bp, hence the threshold. You could lower the threshold; but keep in mind that a unitig could hold a gene sequence *partially*. Lowering the threshold may result in a very partial gene sequence and then result in a less precise annotation.

# Prodigal

Prodigal finds genes in sequences. It will output gene coordinates as well as the protein translation of the genes detected.

# MicrobeAnnotator

The protein sequences obtained from Prodigal are annotated by MicrobeAnnotator. MicrobeAnnotator will look for annotations recursively in several databases. The results will be a matrix of pathway completions, a barplot of pathways complete at more than 50%, and a heatmap with pathways clustered by completion values. this makes the comparison of condition easier by contrast.