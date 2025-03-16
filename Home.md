
## Table of Contents
**[1. Gene level RNA-seq analysis](#Gene-level-RNA-seq-analysis)**<br>
**[2. Isoform level RNA-seq analysis](#Isoform-level-RNA-seq-analysis)**<br>
**[3. ChIP-seq analysis](#ChIP-seq-analysis)**<br>
**[4. Visualization](#Visualization)**<br>


## 1. Gene level RNA-seq analysis <a name="Gene-level-RNA-seq-analysis"></a><br>

**Differential expression analysis between brain and liver using EdgeR.**

In this analysis, coefficient 3 was used in the design matrix because it corresponds to the comparison of Liver vs. Brain. Brain is the reference level, thus, a positive logFC indicates higher expression in Liver, while a negative logFC indicates higher expression in Brain.

A total of 225 genes were found differentially expressed with an adjusted p-value (FDR) < 0.01 and an absolute logFC > 10. Specifically, 118 genes are overexpressed in Brain (compared to Liver) and 107 in Liver (compared to Brain). Most of these are protein-coding genes.

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/heatmap.brain_X_liver.png" width=80% height=80%>


**Gene ontology enrichment analysis (for biological processes) of the two sets of DEGs using GOstats.**

For the gene set overexpressed in Brain, 132 GO terms were enriched. Results were visualized with REVIGO:

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/over_brain_X_liver.png" width=80% height=80%>

For the gene set overexpressed in Liver, 119 GO terms were enriched. REVIGO visualization is shown below:

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/over_liver_X_brain.png" width=80% height=80%>

## 2. Isoform level RNA-seq analysis <a name="Isoform-level-RNA-seq-analysis"></a><br>

**Differential splicing analysis using SUPPA between brain and liver.**

Splicing events evaluated include:

- Skipping exon (SE): dPSI threshold = 0.5
- Intron retention (RI): dPSI threshold = 0.3
- Mutually exclusive exons (MX): dPSI threshold = 0.3
- Alternative first exon (AF): dPSI threshold = 0.7

A p-value threshold of 0.05 was applied uniformly across event types. Heatmaps for the top differential splicing events were generated as follows:

**Skipping exon**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/output_heatmap_Brain-Liver_top_SE_events.png" width=60% height=60%>

**Intron retention**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/output_heatmap_Brain-Liver_top_RI_events.png" width=70% height=70%>

**Mutually exclusive exons**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/output_heatmap_Brain-Liver_top_MX_events.png" width=80% height=80%>

**Alternative first exon**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/output_heatmap_Brain-Liver_top_AF_events.png" width=80% height=80%>


## 3. ChIP-seq analysis <a name="ChIP-seq-analysis"></a><br>

**Analysis of H3K4me3 peaks using bedtools intersect.**

Peaks were classified as follows (and visualized using a bar plot):

- Brain-specific peaks: 5 143
- Liver-specific peaks: 7 324
- Common peaks (shared between Brain and Liver): 19 356

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/barplot_peaks.png" width=50% height=50%>

## 4. Visualization <a name="Visualization"></a><br>

**Create a BED file of 200bp up/downstream TSS of genes and overlap DEGs (step 1) with the 3 sets of H3K4me3 peaks classified in the previous step (4). Show three examples in the UCSC genome browser, including RNA-seq, ChIP-seq and ATAC-seq tracks. Ideally, one example of each peak set (shared peak, peak exclusively called in brain and peak exclusively called in liver).**

A BED file was generated containing 200 bp upstream and downstream of each gene’s Transcription Start Site (TSS). This BED file was created to capture promoter regions where regulatory elements—like H3K4me3 peaks—are usually found (highlighted with blue in the images). Finally, DEGs were extracted and overlapped with the three sets of H3K4me3 peaks to correlate gene expression changes with chromatin state and chromatin accessibility. 

UCSC Genome Browser extracts of 3 genes are shown below as examples:

**Gene TSS overexpressed in brain with brain-specific peaks**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/examples_DEGs/olig3.png">

Scg5 TSS exhibits brain differential expression. The brain-specific H3K4me3 peak at the TSS marks an active promoter, which correlates with a higher chromatin accessibility explained by ATAC-seq peaks. This is consistent with the higher RNA-seq signal in the brain, confirming transcriptional activation. In contrast, the liver shows weak chromatin accessibility and transcriptional activity at this locus, despite the presence of H3K4me3, suggesting that additional tissue-specific transcription factors or enhancers contribute to Scg5 activation exclusively in the brain.

**Gene TSS overexpressed in brain with common peaks**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/examples_DEGs/diras1.png">

Diras1 locus exhibits strong transcriptional activity in brain while no activity in liver, as shown by RNA-seq data.
A common H3K4me3 peak at the diras1 promoter in both Brain and Liver suggests the locus is marked as active in both tissues. However, the chromatin accessibility profile (ATAC-seq) indicates that the promoter is more accessible in the brain, which likely facilitates higher transcription factor binding and gene activation.

**Gene TSS overexpressed in liver with liver-specific peaks**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/examples_DEGs/spp2.png">

The Spp2 TSS shows liver-specific ATAC-seq peak at the TSS, indicating open chromatin, coupled with a high H3K4me3 signal, marking an active promoter. This aligns with the strong RNA-seq expression in the liver, confirming active transcription. In contrast, the brain shows minimal chromatin accessibility, weak H3K4me3 enrichment, and negligible transcription as expected as spp2 is a differentially expressed gene in Liver. 





The Fam214b gene exhibits alternative first exon usage, as evidenced by RNA-seq data showing distinct transcription start sites (TSS) in liver and brain. ATAC-seq tracks confirm open chromatin regions at these TSS, while ChIP-seq data indicate differential histone modifications, reinforcing the tissue-specific regulation of transcription initiation.




The Hmbs locus shows RNA-seq data revealing distinct transcription start sites. This differential exon usage is accompanied by variations in chromatin accessibility, showing strong peaks at the respective promoter regions in a tissue-specific manner. ChIP-seq data indicate distinct histone modification patterns, reinforcing the presence of tissue-specific regulatory mechanisms governing Hmbs expression.




