
## Table of Contents
**[1. Gene level RNA-seq analysis](#Gene-level-RNA-seq-analysis)**<br>
**[2. Isoform level RNA-seq analysis](#Isoform-level-RNA-seq-analysis)**<br>
**[3. ChIP-seq analysis](#ChIP-seq-analysis)**<br>
**[4. Visualization](#Visualization)**<br>


## 1. Gene level RNA-seq analysis <a name="Gene-level-RNA-seq-analysis"></a><br>

**Differential expression analysis between brain and liver using the EdgeR.**
<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/heatmap.brain_X_liver.png" width=70% height=70%>

**Gene ontology enrichment analysis (for biological processes) of the two sets of DEGs using the command line wrapper of GOstats R package.**

Brain vs Liver:
<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/over_brain_X_liver.png" width=70% height=70%>

Liver vs Brain:
![](https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/over_liver_X_brain.png)

## 2. Isoform level RNA-seq analysis <a name="Isoform-level-RNA-seq-analysis"></a><br>
**Differential splicing analysis using SUPPA between brain and liver for skipping exon, intron retention, mutually exclusive exon and alternative first exon.**

## 3. ChIP-seq analysis <a name="ChIP-seq-analysis"></a><br>

**Find H3K4me3 peaks shared by brain and liver and the ones exclusively found in each tissue using the narrow peaks found in /tutorial/results using bedtools intersect.**


## 4. Visualization <a name="Visualization"></a><br>

**Create a BED file of 200bp up/downstream TSS of genes and overlap DEGs (step 1) with the 3 sets of H3K4me3 peaks classified in the previous step (4). Show three examples in the UCSC genome browser, including RNA-seq, ChIP-seq and ATAC-seq tracks. Ideally, one example of each peak set (shared peak, peak exclusively called in brain and peak exclusively called in liver).**
