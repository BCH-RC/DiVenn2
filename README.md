## **DiVenn 2**

**An interactive and integrated web-based visualization and enrichment tool for comparing gene lists from bulk and single-cell RNA-seq data**

🔗 **Launch DiVenn 2**: https://divenn.tch.harvard.edu/v2

📄 **Original publication**: [Front. Genet. 2019 – DiVenn](https://www.frontiersin.org/journals/genetics/articles/10.3389/fgene.2019.00421/full)

🎥 **Tutorial video**: [Watch on YouTube](https://www.youtube.com/watch?v=OypczjArKoo)

---

<div align="center">
  <img src="./images/DiVenn2_Flowchart_202612.jpg" alt="DiVenn 2 Flow chart" width="600px"/>
  <p><em>DiVenn 2 Flow chart</em></p>
</div>

<div align="left">
  <img src="./images/homepage_202612.jpg" alt="DiVenn 2 Web Interface" width="100%"/>
  <p><em>Figure 1: DiVenn 2 home page interface. Classic analysis mode and a new scRNAseq analysis mode can be selected.</em></p>
</div>

---

### Table of Contents
- [Overview](#overview)
- [Introduction](#introduction)
- [Key Features](#key-features)
- [Input & Data Preparation](#input--data-preparation)
  - [Classic Analysis](#classic-analysis)
  - [Single-cell RNA-seq Analysis](#single-cell-rna-seq-analysis)
- [Visualization & Interaction](#visualization--interaction)
- [Enrichment Analysis](#enrichment-analysis)
- [scRNAseq analysis and visualization](#scrnaseq-analysis-and-visualization)
- [Export Options](#export-options)
- [Citation](#citation)

### Overview
DiVenn 2 is a major upgrade to the original [DiVenn platform](https://www.frontiersin.org/journals/genetics/articles/10.3389/fgene.2019.00421/full), 
developed to support comprehensive and customizable comparison of gene lists from **bulk** level omics data and **single-cell RNA-seq (scRNA-seq)** datasets.
This release brings enhanced visualization, expanded species and ID support, built-in GO/KEGG enrichment tools, AI interpretation of enrichment results, and scRNAseq data analysis and visualization all through a simple, interactive web interface.

### Introduction
Gene expression data from different biological states - such as mutant, double mutant, and wild-type samples - are commonly compared using Venn diagram tools. These comparisons help identify shared and unique genes
between conditions and gain insights into their biological roles, especially through associated pathways and gene ontology (GO) terms.

To address the limitations of static Venn diagrams and to better explore these relationships, we originally developed [DiVenn](https://divenn.tch.harvard.edu/v1), an interactive web-based tool
that visualizes gene list overlaps using force-directed graphs enriched with integrated biological annotations. 
The platform was widely adopted for its ability to provide expression context and functional annotation through connected GO and KEGG pathway data.

Building on that foundation, **DiVenn 2** is a major upgrade to the original version. This release introduces new functionalities designed to support **bulk and scRNA-seq** workflows with greater customization, scalability, and analytic depth.

#### Key Features
  
-   Comparison of up to **15 gene sets** simultaneously.
-   Supports both **bulk** and **scRNA-seq** inputs.
-   Interactive **force-directed network graphs** for dynamic visualization.
-   Integrated **GO/KEGG pathway enrichment analysis** via the `clusterProfiler` R package.
-   Interactive plots with high-resolution exports.
-   Supports **27 species**, including lesser-studied organisms. 
-   Accepts multiple gene ID types: **NCBI/Entrez, Ensembl, UniProt, Gene Symbol and Plant-specific ID types**.
-   Built-in scripts and Docker pipelines for scRNA-seq data preprocessing.

DiVenn 2 is freely available at <https://divenn.tch.harvard.edu/v2>.

---

### Input & Data Preparation

👉 [Sample Files](https://divenn.tch.harvard.edu/v2/data.php)

#### Classic Analysis
Classic analysis shares the same functionalities as the original DiVenn and is designed for results from bulk RNA-seq and other analyses. DiVenn 2 accepts two input formats for classic analysis: 

- **Two-column tab-delimited files**: 
  - First column: Gene IDs
  - Second column: Gene regulation values (1 for up-regulated, 2 for down-regulated genes)
 
- **Gene expression data**: The first column is gene IDs and the second column is gene regulation values. The gene regulation value should be obtained 
from differentially expressed (DE) genes. Users can select the cut-off value of fold change (for example, two-fold change) to define their DE genes. 
To simplify this gene regulation value, we require users to use “1” to represent up-regulated genes and “2” to represent down-regulated genes based 
on their own cut-off value of fold change. Additional columns can be added to include custom annotations, which could be useful for unsupported species.


##### Interface Instructions
1. Select the `Classic Analysis` tab on the DiVenn homepage.  
2. Choose your species (required for pathway/GO enrichment).
3. Select input ID type and number of experiments (up to 15).
4. Upload files for each experiment.
5. Click `Submit` to visualize.

<div align="left">
  <img src="./images/classic_loadData_202604.jpg" alt="Classic load Data"  width="100%"/>
  <p><em>Figure 2: Data input in classic analysis mode</em></p>
</div>

#### Single-cell RNA-seq Analysis

An annotated `.h5ad` (H5 AnnData) file of single-cell data is accepted as the input. If users have a `.rds` file from the Seurat pipeline, we provide a Docker pipeline to preprocess and convert the data. DiVenn can perform differentially expressed gene analysis at the single-cell level using default methods in Seurat and Scanpy, as well as pseudobulk DEG analysis (e.g., via PyDESeq2). Users can use the Docker pipeline described below to adjust parameters and choose their preferred DEG mode.

**Note**: Only Chrome and Firefox are supported for processing `.h5ad` files in the browser. If you encounter problems with large files (for example, larger than 5GB), please consider using our Docker pipeline for preprocessing.

##### Docker Pipeline
- Accepts `.rds` (Seurat) or `.h5ad` (Scanpy) files.
- Performs DEG analysis (supporting both standard single-cell tests and pseudobulk modeling) and generates a `.h5ad` file with computed DEGs.
- [Docker workflow details](./scRNAseq_preprocessing/docker)

<div align="left">
  <img src="./images/Flowchart-DEGprep.png" alt="Docker workflow for DEG preprocessing"  width="100%"/>
  <p><em>Figure 3: Workflow of the Docker pipeline for DEG preprocessing</em></p>
</div>

##### Interface Instructions
1. Select the `scRNAseq Analysis` tab.
2. Choose your species.
3. Choose the ID type.
4. Click the `Load File` button to go to a separate page.

<div align="left">
  <img src="./images/scRNAseq_loadData_202607.jpg" alt="scRNA data input" width="100%"/>
  <p><em>Figure 4: Interface of scRNAseq data input</em></p>
</div>

In the new page, users can load a `.h5ad` file. DiVenn will detect whether the file contains DEG results either from the Docker pipeline or Scanpy. Users can select DEG lists for visualization and comparison in DiVenn.

<div align="left">
  <img src="./images/scRNAseq_precomp_DEG.jpg" alt="scRNA data DEG lists" width="100%"/>
  <p><em>Figure 5: Interface to select precomputed DEG lists from scRNAseq data</em></p>
</div>

If no DEG results are found, users can select annotations from the file to calculate DEGs on the fly. Users should first choose the annotation of comparison conditions (e.g., disease and control) and then the cell subsets to compare in (e.g., cell types). The selected annotations will be used in the next step to select the comparisons, for example, condition 1 vs. condition 2 in selected cell subsets, respectively. Multiple selection is supported by pressing the Shift key. More pairs of conditions can be added by clicking `Add Condition`. After clicking `Calculate DEG`, the significant DEG lists will be shown similarly to the precomputed results.

<div align="left">
  <img src="./images/scRNAseq_select_conditions_202612.jpg" alt="scRNA comparison selection" width="100%"/>
  <p><em>Figure 6: Interface to select DEG comparisons</em></p>
</div>

If there are replicates in the dataset, users can choose to perform pseudobulk DEG analysis with DESeq2, which is implemented in [Rust](https://github.com/necoli1822/rust_deseq2) and compiled to WebAssembly. Another dropdown selection for which annotation to use for aggregation (for example, sample IDs) will then be presented. It is recommended to have at least 3 replicates for each comparison group for pseudobulk analysis. 


<div align="left">
  <img src="./images/scRNAseq_directed_graph.jpg" alt="scRNA Force Directed Graph" height="50%" width="100%"/>
  <p><em>Figure 7: scRNA Force Directed Graph</em></p>
</div>


##### Notes
- Use your own comparison names (e.g. `WT_vs_KO`), but **do not start names with a number**
- You can choose from gene ID types including Ensembl, UniProt, gene symbol, NCBI/Entrez, and plant-specific IDs from the Phytozome database
- You can upload up to 15 experiment data sets for comparison 
- Choose between 27 supported species from a drop-down menu

---

### Visualization & Interaction

#### Force-Directed Graph
- Scrolling with the mouse wheel zooms in and out of the graph.
- Left-clicking highlights edges (expression patterns).
- Double-clicking the same node hides the connecting edge colors.
- Right-clicking a node displays a context menu with additional functions, such as opening the gene or group detail window, showing or hiding node labels, and viewing feature plots for scRNA-seq data (Figure 8).
- A floating group inspector in the corner provides a quick summary of the group on mouse hover and allows users to open the gene detail window.
- Left-clicking a gene node highlights the gene group along with its corresponding input experimental condition nodes. Users can use `Shift+click` to add multiple groups to the selection. The group details window can display the union of the selected groups for downstream analyses, such as the GO and pathway enrichment analyses discussed below (Figure 9).

<div align="left">
  <img src="./images/scRNAseq_directed_graph_geneInfo.jpg" alt="Right-click functions" width="100%"/>
  <p><em>Figure 8: Right-click context menu</em></p>
</div>

<div align="left">
  <img src="./images/scRNAseq_directed_graph_multi_groups.jpg" alt="Multiple group selection" width="100%"/>
  <p><em>Figure 9: Multiple group selection on DiVenn graph</em></p>
</div>

#### Directional Pattern Plot
DiVenn 2 contains a directional pattern plot to help users find groups with interesting regulatory patterns. The `Directional Pattern Plot` button in the GUI opens a window with a pattern plot showing all unique and overlapping groups with numbers of up-regulated, down-regulated, and discordant genes. When a group consists of multiple overlapping experiments, the number of discordant patterns grows exponentially. Each group in the plot can be expanded to show the breakdown of gene counts across all pattern combinations. Buttons in each row can be clicked to highlight the group on the DiVenn graph (`Locate`) and open the group details with genes selected (`Details`), respectively.

Similarly, within the `Gene group details` window for each group, a directional pattern plot is shown with the distribution of DEGs across all possible regulatory patterns within the group. This can help users to select genes with specific regulatory patterns for further analysis, such as GO enrichment analysis and module score calculation.

<div align="left">
  <img src="./images/scRNAseq_directional_pattern_plot.PNG" alt="Directional Pattern Plot" width="100%" height="60%"/>
  <p><em>Figure 10: Directional Pattern Plot</em></p>
</div>

#### Customization
- Adjust font size, color, and node shape (See figure 11)
- Summarize groups and collapse nodes
- Filter by condition, GO term, or pathway

<div align="left">
  <img src="./images/shape_font_size3.PNG" alt="Customize Appearance" width="100%"/>
  <p><em>Figure 11: Customize Appearance</em></p>
</div>

#### Gene Information
Access detailed gene information by right-clicking nodes and selecting `Gene detail` (See Figure 12).

<div align="left">
  <img src="./images/geneInfo.jpg" alt="Gene Info"  width="100%"/>
  <p><em>Figure 12: Gene Info</em></p>
</div>

---

### Enrichment Analysis

#### KEGG pathway and GO terms
If users need to check the KEGG pathway or GO terms of a group of genes (for example, shared genes between monocytes and erythrocytes comparing disease group versus healthy group, Figure 13), they can choose the `Gene group detail` option after right-clicking a node in the force-directed graph or clicking the `Group details` button in the group preview inspector in the bottom-left corner. The gene annotation table allows users to search with each column such as gene ID, description, GO terms, or KEGG pathways by clicking on the filter icon in the header.

<div align="left">
  <img src="./images/scRNAseq_geneDetails.PNG" alt="Gene Pathway" width="100%"/>
  <p><em>Figure 13: Genes in a group with KEGG and GO annotations</em></p>
</div>

#### GO Enrichment
To perform GO enrichment of genes of interest in the group, whether all genes or a subset of genes with certain patterns, users can choose the `Gene Ontology (GO)` option and click `Run Enrichment` button. It uses `clusterProfiler` R package to perform GO enrichment.

Users can also switch between different GO enrichment categories, namely Biological Process (BP), Molecular Function (MF), and Cellular Component (CC). In the tab for each GO category, the bar chart (Figure 14), tree map plot (Figure 15), AI interpretation (Figure 16), and result table (Figure 17) can be viewed.

By default, the bar chart shows up to 20 significant terms. The GO terms to show can be adjusted from the result table.
<div align="left">
  <img src="./images/GO_barchart_202604.jpg" alt="GO Barplot" width="100%"/>
  <p><em>Figure 14: GO Barplot</em></p>
</div>

The tree map summarizes the GO terms based on the GO hierarchy when more than 10 terms are selected.
<div align="left">
  <img src="./images/GO_treemap_202604.jpg" alt="GO tree map" width="100%" height="60%"/>
  <p><em>Figure 15: GO tree map</em></p>
</div>

The enrichment results are sent to Google's Gemma 4 model for interpretation. Users can add experimental background to help improve the interpretation.
<div align="left">
  <img src="./images/GO_AI_202606.jpg" alt="GO AI interpretation" width="100%"/>
  <p><em>Figure 16: GO AI interpretation</em></p>
</div>

Users can select GO terms and update all the above visualization and AI interpretation results. Multiple selection is supported by pressing the Shift key. The result table also allows users to search within each column and export the table for download.
<div align="left">
  <img src="./images/GO_table_202607.jpg" alt="GO result table" width="100%"/>
  <p><em>Figure 17: GO result table</em></p>
</div>

#### KEGG Enrichment
Similar to GO enrichment, users can perform KEGG pathway analysis by selecting the `KEGG Pathway` option and generating the same visualizations, AI interpretation, and result table.

<div align="left">
  <img src="./images/KEGG_bar_202604.jpg" alt="KEGG Barplot"  width="100%"/>
  <p><em>Figure 18: KEGG Barplot</em></p>
</div>

The tree map summarizes KEGG pathways based on the KEGG BRITE database when more than 10 pathways are selected.
<div align="left">
  <img src="./images/KEGG_treemap_202604.jpg" alt="KEGG tree map" width="100%" height="60%"/>
  <p><em>Figure 19: KEGG tree map</em></p>
</div>

The enrichment results are sent to Google's Gemma model for interpretation. Users can add experimental background to help improve the interpretation.
<div align="left">
  <img src="./images/KEGG_AI_202606.jpg" alt="KEGG AI interpretation" width="100%"/>
  <p><em>Figure 20: KEGG AI interpretation</em></p>
</div>

Users can select KEGG pathways and update all the above visualization and AI interpretation results. Multiple selection is supported by pressing the Shift key. The result table also allows users to search within each column and export the table for download.
<div align="left">
  <img src="./images/KEGG_table_202607.jpg" alt="KEGG result table" width="100%"/>
  <p><em>Figure 21: KEGG result table</em></p>
</div>

#### GOSlim Enrichment
To help reduce the redundancy of GO terms, GOSlim subsets from PANTHER v19 are also provided. Users can perform GOSlim enrichment analysis by selecting the `GOSlim` option, which generates the same visualizations, AI interpretation, and result table as GO enrichment.

#### g:Profiler Enrichment
Several other databases for enrichment analysis from g:Profiler are also provided, including Reactome pathways, WikiPathways, and Human Phenotype Ontology (HPO). The availability of these databases depends on the species, and the analysis is performed through g:Profiler using default parameters with FDR correction. Users can select the desired database and generate the same visualizations, AI interpretation, and result table.


---

### scRNAseq analysis and visualization
When the input `.h5ad` file of scRNAseq data contains UMAP and t-SNE coordinates stored in standard `X_UMAP` and `X_TSNE` slots, DiVenn can visualize the expression of individual genes on the dimensionality reduction plot (often called a feature plot). When right-clicking on a gene node in the DiVenn graph, a `Feature plot` menu option opens a new page.

Users can color the cells by annotations in the file and search for genes to generate feature plots. Cell groups can be hidden by deselecting them from the annotation list.

<div align="left">
  <img src="./images/featurePlot_202606.jpg" alt="Feature plot" width="100%"/>
  <p><em>Figure 22: Feature plot</em></p>
</div>

From the `Gene group detail` window, users can also navigate to the UMAP/t-SNE page by clicking the `UMAP/t-SNE` button. The `addModuleScore` algorithm from the Seurat package is implemented to calculate the module score for this gene group (overlapping between multiple comparisons or unique to a comparison) and uses the score to color the dimensionality reduction plot. Users can also deselect genes from the initial list to recalculate the module score. Clicking on the genes in the list will also render the feature plot for the selected gene.

<div align="left">
  <img src="./images/moduleScorePlot_202612.jpeg" alt="Module score plot" width="100%" height="60%"/>
  <p><em>Figure 23: UMAP plot colored by module score</em></p>
</div>

---

### Export Options

You can export:

- Network diagrams
- Bar plots
- Enrichment tables (.csv)
- Gene/group details reports
- Feature plot and module score plot on UMAP or t-SNE

For scRNAseq data analysis, users can save calculated module scores. The SAVE section in the GUI on the graph page allows users to download the input H5AD file with calculated DEGs (in `/uns`) and module scores (in `/obs`). Other results, such as the enrichment result table and AI interpretation, can also be added for download as a zipped file in the GUI for both analysis modes.

#### Save and Restore Session

Besides saving analysis results, users can also save the current session, including the DiVenn graph layout and aesthetic customizations, as a file. The session can be restored later from the front page to resume the previous analysis.

---

### Citation

Please cite the original DiVenn publication if you use this tool:

> **Sun et al.** *DiVenn: An Interactive and Integrated Web-Based Visualization Tool for Comparing Gene Lists*. Front. Genet. 2019.  
> [https://doi.org/10.3389/fgene.2019.00421](https://doi.org/10.3389/fgene.2019.00421)

---

## Contact & Contributions

DiVenn is developed and maintained by the **Research Informatics Bioinformatics Team at Boston Children's Hospital**.  
For issues or feature requests, [open an issue](https://github.com/BCH-RC/DiVenn2/issues) or reach out through the homepage.

