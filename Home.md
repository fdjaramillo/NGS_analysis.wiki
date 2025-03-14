
## Table of Contents
**[1. Gene level RNA-seq analysis](#Gene-level-RNA-seq-analysis)**<br>
**[2. Isoform level RNA-seq analysis](#Isoform-level-RNA-seq-analysis)**<br>
**[3. ChIP-seq analysis](#ChIP-seq-analysis)**<br>
**[4. Visualization](#Visualization)**<br>


## 1. Gene level RNA-seq analysis <a name="Gene-level-RNA-seq-analysis"></a><br>

**Differential expression analysis between brain and liver using EdgeR.**
<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/heatmap.brain_X_liver.png" width=70% height=70%>

A total of 225 genes where found differentially expressed with an adjusted pval (by FDR) < 0.01 and a logFC greater than 10 in absolute value. 118 over brain vs liver and 107 over liver vs brain. The majority of them are protein coding genes.

**Gene ontology enrichment analysis (for biological processes) of the two sets of DEGs using the command line wrapper of GOstats R package.**

Genes overexpressed in brain compared to liver:

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/over_brain_X_liver.png" width=70% height=70%>

Genes overexpressed in liver compared to brain:

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/over_liver_X_brain.png" width=70% height=70%>

## 2. Isoform level RNA-seq analysis <a name="Isoform-level-RNA-seq-analysis"></a><br>
**Differential splicing analysis using SUPPA between brain and liver for skipping exon, intron retention, mutually exclusive exon and alternative first exon.**

The pval threshold for selecting the top splicing events was 0.05 for all of them.
For each splicing event type, different dPSI thresholds were chosen to ... They are:

Skipping exon with deltaPSI 0.5

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/output_heatmap_Brain-Liver_top_SE_events.png" width=70% height=70%>

Intron retention with deltaPSI 0.3

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/output_heatmap_Brain-Liver_top_RI_events.png" width=70% height=70%>

Mutually exclusive with deltaPSI 0.3

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/output_heatmap_Brain-Liver_top_MX_events.png" width=70% height=70%>

Alternative first with deltaPSI 0.7

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/output_heatmap_Brain-Liver_top_AF_events.png" width=70% height=70%>


## 3. ChIP-seq analysis <a name="ChIP-seq-analysis"></a><br>

**Find H3K4me3 peaks shared by brain and liver and the ones exclusively found in each tissue using using bedtools intersect.**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/barplot_peaks.png" width=70% height=70%>

5143 Brain-specific_peaks.bed
7324 Liver-specific_peaks.bed
19356 commonPeaks_Brain_Liver.bed

## 4. Visualization <a name="Visualization"></a><br>

**Create a BED file of 200bp up/downstream TSS of genes and overlap DEGs (step 1) with the 3 sets of H3K4me3 peaks classified in the previous step (4). Show three examples in the UCSC genome browser, including RNA-seq, ChIP-seq and ATAC-seq tracks. Ideally, one example of each peak set (shared peak, peak exclusively called in brain and peak exclusively called in liver).**

(something yo write)

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/examples_DEGs/olig3.png" width=70% height=70%>

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/examples_DEGs/diras1.png" width=70% height=70%>

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/examples_DEGs/spp2.png" width=70% height=70%>


DE_over_brain_X_liver_TSS_gene_Brain-specific_peaks.bed
chr10   19356360-19356760        ENSMUSG00000045591.5   olig3
chr14   48667444-48667844        ENSMUSG00000021848.11  otx2

DE_over_brain_X_liver_TSS_gene_commonPeaks_Brain_Liver.bed
chr10   81025462-81025862        ENSMUSG00000043670.4   diras1

DE_over_liver_X_brain_TSS_gene_Liver-specific_peaks.bed
chr1    88406761-88407161        ENSMUSG00000026295.8   spp2
