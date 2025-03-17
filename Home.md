
## Table of Contents
**[1. Differential expression analysis](#Differential-expression-analysis-between-brain-and-liver-using-EdgeR)**<br>
**[2. Gene ontology enrichment](#Gene-ontology-enrichment-analysis-of-the-two-sets-of-DEGs-using-GOstats)**<br>
**[3. Differential splicing analysis](#Differential-splicing-analysis-using-SUPPA-between-brain-and-liver)**<br>
**[4. Analysis of H3K4me3 peaks](#Analysis-of-H3K4me3-peaks-using-bedtools-intersect)**<br>
**[5. Examples of differentially expressed genes with H3K4me3 peaks](#Examples-of-differentially-expressed-genes-with-H3K4me3-peaks)**<br>
**[6. Examples of alternative first exon](#Examples-of-alternative-first-exon)**<br>


## 1. Differential expression analysis between brain and liver using EdgeR <a name="Differential-expression-analysis-between-brain-and-liver-using-EdgeR"></a><br>

In this analysis, coefficient 3 was used in the design matrix because it corresponds to the comparison of Liver vs. Brain. Brain is the reference level, thus, a positive logFC indicates higher expression in Liver, while a negative logFC indicates higher expression in Brain.

A total of 225 genes were found differentially expressed with an adjusted p-value (FDR) < 0.01 and an absolute logFC > 10. Specifically, 118 genes are overexpressed in Brain (compared to Liver) and 107 in Liver (compared to Brain). Most of these are protein-coding genes.

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/heatmap.brain_X_liver.png" width=80% height=80%>



## 2. Gene ontology enrichment analysis (for biological processes) of the two sets of DEGs using GOstats <a name="Gene-ontology-enrichment-analysis-of-the-two-sets-of-DEGs-using-GOstats"></a><br>

**Brain-Specific Gene Expression**

For the gene set overexpressed in Brain, 132 GO terms were enriched. Results were visualized with REVIGO:

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/over_brain_X_liver.png" width=80% height=80%>

Enriched terms include dominant categories related to developmental processes, neurogenesis, and regulation of gene expression. The enrichment of nucleic acid metabolism and DNA-templated transcription regulation suggests a high demand for gene expression control, essential for neuronal function and plasticity. The cell motility and neuron migration terms highlight key processes in brain development, as neurons must migrate to their correct locations during embryogenesis and synaptic remodeling. Additionally, the presence of multicellular organism development, cell fate commitment, and neurogenesis-related terms such as glial cell fate specification and spinal cord patterning, reinforces the brain’s dynamic structural and functional plasticity. The inclusion of epithelial cell differentiation and neural precursor cell proliferation suggests ongoing processes in maintaining neural stem cell populations and facilitating brain repair. The enrichment of dendrite self-avoidance and sensory organ morphogenesis reflects the complexity of neuronal circuit formation and sensory processing.


**Liver-Specific Gene Expression**

For the gene set overexpressed in Liver, 119 GO terms were enriched. REVIGO visualization is shown below:

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/over_liver_X_brain.png" width=80% height=80%>

Key categories include lipid metabolism, peptide secretion, and response to external stimuli. The transport and localization of lipids, such as phospholipid efflux and vitamin transport, are crucial for hepatic function, as the liver plays a central role in lipid metabolism and systemic lipid homeostasis. The metabolic processes, including fatty acid metabolism and organic acid biosynthesis, reflect the liver’s role in energy storage, detoxification, and synthesis of essential biomolecules. Additionally, the enrichment of peptide secretion and response to peptide hormone pathways suggests the liver’s endocrine functions, particularly in regulating glucose homeostasis through insulin and glucagon signaling. The presence of negative regulation of cytokine production and immune response processes indicates the liver's involvement in immune modulation and inflammation control, essential for maintaining metabolic balance.


## 3. Differential splicing analysis using SUPPA between brain and liver <a name="Differential-splicing-analysis-using-SUPPA-between-brain-and-liver"></a><br>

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



## 4. Analysis of H3K4me3 peaks using bedtools intersect <a name="Analysis-of-H3K4me3-peaks-using-bedtools-intersect"></a><br>

Peaks were classified as follows (and visualized using a bar plot):

- Brain-specific peaks: 5 143
- Liver-specific peaks: 7 324
- Common peaks (shared between Brain and Liver): 19 356

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/barplot_peaks.png" width=50% height=50%>



## 5. Examples of differentially expressed genes with H3K4me3 peaks <a name="Examples-of-differentially-expressed-genes-with-H3K4me3-peaks"></a><br>

A BED file was generated containing 200 bp upstream and downstream of each gene’s Transcription Start Site (TSS). This BED file was created to capture promoter regions where regulatory elements—like H3K4me3 peaks—are usually found (highlighted with blue in the images). Finally, DEGs were extracted and overlapped with the three sets of H3K4me3 peaks to correlate gene expression changes with chromatin state and chromatin accessibility. 

UCSC Genome Browser extracts of 3 genes are shown below as examples:

**Gene TSS overexpressed in brain with brain-specific peaks**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/examples_DEGs/scg5.png">

Scg5 TSS exhibits brain differential expression. The brain-specific H3K4me3 peak at the TSS marks an active promoter, which correlates with a higher chromatin accessibility explained by ATAC-seq peaks. This is consistent with the higher RNA-seq signal in the brain, confirming transcriptional activation. In contrast, the liver shows weak chromatin accessibility and transcriptional activity at this locus, despite the presence of H3K4me3, suggesting that additional tissue-specific transcription factors or enhancers contribute to Scg5 activation exclusively in the brain.

**Gene TSS overexpressed in brain with common peaks**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/examples_DEGs/diras1.png">

Diras1 locus exhibits strong transcriptional activity in brain while no activity in liver, as shown by RNA-seq data.
A common H3K4me3 peak at the diras1 promoter in both Brain and Liver suggests the locus is marked as active in both tissues. However, the chromatin accessibility profile (ATAC-seq) indicates that the promoter is more accessible in the brain, which likely facilitates higher transcription factor binding and gene activation.

**Gene TSS overexpressed in liver with liver-specific peaks**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/examples_DEGs/spp2.png">

The Spp2 TSS shows liver-specific ATAC-seq peak at the TSS, indicating open chromatin, coupled with a high H3K4me3 signal, marking an active promoter. This aligns with the strong RNA-seq expression in the liver, confirming active transcription. In contrast, the brain shows minimal chromatin accessibility, weak H3K4me3 enrichment, and negligible transcription as expected as spp2 is a differentially expressed gene in Liver. 



## 6. Examples of alternative first exon <a name="Examples-of-alternative-first-exon"></a><br>

**Fam214b gene**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/examples_splicing/fam214b.png">

The Fam214b gene exhibits alternative first exon usage, as evidenced by RNA-seq data showing distinct transcription start sites (TSS) in liver and brain. ATAC-seq tracks confirm open chromatin regions at these TSS, while ChIP-seq data indicate differential histone modifications, reinforcing the tissue-specific regulation of transcription initiation.

**Hmbs gene**

<img src="https://github.com/fdjaramillo/NGS_analysis/blob/main/plots/examples_splicing/hmbs.png">

The Hmbs locus shows RNA-seq data revealing distinct transcription start sites. This differential exon usage is accompanied by variations in chromatin accessibility, showing strong peaks at the respective promoter regions in a tissue-specific manner. ChIP-seq data indicate distinct histone modification patterns, reinforcing the presence of tissue-specific regulatory mechanisms governing Hmbs expression.

