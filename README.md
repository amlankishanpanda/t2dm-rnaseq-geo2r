RNA-Seq Differential Gene Expression Analysis in Type 2 Diabetes Mellitus (GSE185011)


Overview

This repository presents a reproducible transcriptomic analysis of peripheral blood mononuclear cells (PBMCs) from Type 2 Diabetes Mellitus (T2DM) patients versus healthy controls using the NCBI GEO2R (DESeq2) pipeline. The workflow identifies differentially expressed genes (DEGs) and candidate immune/inflammatory biomarkers associated with T2DM.

Dataset & Experimental Design

• Accession ID: GSE185011 (Homo sapiens, Peripheral Blood Mononuclear Cells)
• Sequencing Platform: GPL24676 (Illumina NovaSeq 6000 — Bulk RNA-Seq profiling mRNA & lncRNA)
• Samples Analyzed (n = 10):
	• Healthy Controls (n = 5): GSM5603427, GSM5603428, GSM5603429, GSM5603430, GSM5603431
	• T2DM Patients (n = 5): GSM5603432, GSM5603433, GSM5603434, GSM5603435, GSM5603436
• Statistical Method & Thresholds: DESeq2 negative binomial modeling with Benjamini–Hochberg FDR correction (padj < 0.05)

Key Findings

• Significant DEGs Identified: 656 out of 18,995 tested genes (padj < 0.05), matching the exact DEG count benchmarked in Chen et al. (2024), Nutrition & Diabetes.
• Quality Control: Log10 normalized count boxplots (medians ~2.3–2.4), UMAP clustering, dispersion trend curves, and adjusted p-value histograms confirmed robust normalization and group separation.
• Biological Interpretation: Top dysregulated genes are heavily enriched in granulocyte/myeloid immune activation and chronic low-grade inflammation.

Top Differentially Expressed Genes (Control vs. T2DM Contrast)

(Note: Under the control vs diabetic contrast, negative log2FC indicates higher expression in T2DM patients, while positive log2FC indicates higher expression in healthy controls.)

Gene Symbol	Gene ID	Description	log2FC	Adjusted P-value (padj)	Base Mean
PRSS33
	260429	Serine protease 33	-4.569	3.08e-17	102.2
SIGLEC8
	27181	Sialic acid binding Ig-like lectin 8	-4.839	9.83e-17	62.6
ALOX15
	246	Arachidonate 15-lipoxygenase	-4.756	1.51e-14	332.9
CD163
	9332	CD163 scavenger receptor molecule	+2.390	2.12e-11	3909.6
IL5RA
	3568	Interleukin 5 receptor subunit alpha	-1.767	< 0.05	—


Visualizations

### Volcano Plot (padj < 0.05)

![Volcano Plot](plots/volcano_plot.png)

### Sample Normalization Boxplot & UMAP

![Sample Normalization Boxplot](plots/boxplot.jpg)

![UMAP Plot](plots/umap_plot.png)




Author

Amlan Kishan Panda
B.Tech Biotechnology | Centurion University of Technology and Management (CUTM), Bhubaneswar
LinkedIn:www.linkedin.com/in/amlan-kishan-panda-6196003a2
