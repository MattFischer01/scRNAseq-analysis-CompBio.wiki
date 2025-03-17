# **Design Doc**
***



## **Overview**
Multiple sclerosis is a chronic inflammatory disease of the central nervous system (CNS). Understanding the pathomechanisms of MS and other neurological disorders is complicated given the dynamic interplay between the many cell types of the CNS and the immune system. Astrocytes in particular are thought to contribute to the pathogenesis of MS, but little is known about their role in progression of disease. Astrocytes are the most abundant cells in the brain and under normal conditions, they are necessary to maintain homeostasis of the neurons. Tools such as Single-Cell RNA-seq allow an interrogation of the various cell populations and their complex interplay, particularly, understanding the heterogeneity within astrocytes themselves. The authors of “MAFG-driven astrocytes promote CNS inflammation” utilizes scRNAseq to better understand the role of astrocytes in MS using mice induced with autoimmune encephalomyelitis as a model. 

	Single-Cell RNA-seq allows the isolation, measurement, and analysis of gene expression profiles for hundreds of thousands of cells, at a single cell level. With molecular markers to identify cell types, one can cluster based on cell populations, allowing for various analyses of intra- and inter- cell population dynamics, crosstalks, and differentially expressed genes. Combining this tool with cells from wild-type mice and treatment mice, as seen in the study above, allows for high-throughput analysis of cell specific pathomechanisms of disease. This greatly enhances our ability to understand mechanisms of disease in complex tissues. 

The main goal of this project is to reproduce the pipeline for scRNAseq analysis seen in figure 1 of “MAFG-driven astrocytes promote CNS inflammation”. Thus, we aim to provide a user-friendly step-by-step guide for processing and assembling single-cell paired-end reads, using Seurat to perform cluster analysis of cell populations and MAST for differentially expressed gene analysis, and visualizing the data to interpret results. Analyzing high-throughput scRNAseq data is highly dependent on the researcher and the questions being asked, so our long-term goal is to create a pipeline to process raw data into a manageable and user-friendly analysis tool for the researcher to ask their own questions.

References: 
1. Giladi and Amit, “Single-Cell Genomics: A Stepping Stone for Future Immunology Discoveries.” Cell. 2018 
2. Ludwin et al., “Astrocytes in Multiple Sclerosis.”. MSJ. 2016
3. Wheeler et al., “MAFG-Driven Astrocytes Promote CNS Inflammation.” Nature. 2020


## **Context**
In this study, mice were induced with autoimmune encephalomyelitis to simulate inflammation experienced due to multiple sclerosis. With the growth of single-cell sequencing methods, researchers were able to sample thousands of astrocytes from these mice simultaneously, allowing for insights into the cell populations and expression profiles at play in CNS inflammation. We have sequencing results from a mix of mice in the naive, priming, peak, and remission stages of disease or CFA. We will apply a series of bioinformatic tools including Drop-Seq, STAR, Seurat, and MAST, allowing for clustering of astrocytes based on common gene expression patterns. The hope is that this work may illuminate key mechanisms of inflammation in multiple sclerosis patients. 


## **Goals**
* Create a python wrapper script to run Drop-Seq, STAR, Seurat, and MAST in sequence, allowing the user to easily generate relevant plots and results from scRNA fastq files
* Compare our results to Figure 1 in the reference paper, investigating and accounting for any differences 


## **Non - Goals**
* Create a python wrapper script that generates all possible plots and results for a given set of input data—the wrapper will primarily focus on replicating the plots from Figure 1 of our reference paper
* Generating experimental diagrams—Figure 1 parts a and h contain some experimental diagrams, which we do not plan to replicate exactly. We will perform our own explanation of the procedure, potentially creating our own visual explanations


## **Proposed Solution**


### Dependencies and Data
The following tools must be downloaded and installed to operate the entire pipeline. 
1. SRA Toolkit: https://anaconda.org/bioconda/sra-tools. SRA Toolkit also requires that conda and bioconda be installed before downloading the SRA Toolkit with bioconda.
2. Conda: https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html 
3. Bioconda: https://bioconda.github.io/ 
4. Drop-Seq: https://github.com/broadinstitute/Drop-seq 
5. Picard: https://github.com/broadinstitute/picard 
6. STAR: https://github.com/alexdobin/STAR 
7. Seurat - R Package: https://cran.r-project.org/web/packages/Seurat/index.html 
8. MAST: https://github.com/RGLab/MAST 




-------------------------------------------------------------------------------------------------------------------------
### Workflow 
#### Part 1: 

1. Download Fastq RNA-seq files from SRA
* Use “wget” and “fasterq-dump” commands to do this
2. Perform QC and prep reads for alignment using Drop-Seq 
* Input: 
** Paired-end fastq files
** 5’ adapter sequences (for trimming)
* Output: 
** BAM file with reads aligned and trimmed 
** Fastq files generated from the BAM (input for step 3!)
3. Use STAR to map reads to the mouse reference genome 
* Input: 
** Mouse Reference Genome GRCm38.p6 (.fasta format)
** Fastq files from step 2
* Output: 
** BAM file of mapped and unmapped reads, sorted by coordinate
4. Quantify Gene Expression using Drop-Seq 
* Input: 
** BAM file from step 3
** File of genomic features for mus musculus (.gtf format): http://useast.ensembl.org/info/data/ftp/index.html
* Output: 
** Gene expression matrix, with genes as rows and columns as cells
** Summary of the number of genes and transcripts observed per cell
			
#### Part 2: 
1. Obtain gene expression counts, which can come from: 
* Drop-Seq results from part 1.4
* Gene Expression Omnibus (GEO): https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE129609
2. Cluster cells with Seurat
* Input: Gene expression matrix from step 1
* Output: 
** Quality check plots of expression and feature counts
** Normalized gene expression counts matrix
** List of most variable features within the dataset
** Results of a principal component analysis (PCA), showing gene correlation with single cells
** Heatmap of gene expression in each cell
** UMAP showing cell clusters, color-coded by treatment group
3. Compare clusters using MAST
* Input: Normalized gene expression matrix from step 2
* Output: 
** More heatmaps and PCA plots for visualization
** Data frame of most differentially expressed genes (DEGs)
** Violin plot for each DEG, comparing between clusters
** Heatmap of gene set enrichment analysis
4. Additional Pathway Analysis (optional) - use Qiagen Ingenuity Pathway Analysis
* (this is performed through Qiagen’s online platform, separately from the wrapper script)
* Input: Gene expression matrix, with differences in expression levels between groups
* Output: plot of enriched pathways, similar to Figure 1f in the reference paper
5. Subset cells to those with astrocyte markers, perform steps 2-4 again






## **Milestones**

<html><body>
<!--StartFragment--><div dir="ltr" style="margin-left:0pt;" align="left" id="docs-internal-guid-acfea9c1-7fff-a4eb-21b2-55dbc199bf2d">
Week | Due Dates | Tyler | Matt | Elise
-- | -- | -- | -- | --
Week 1 |   | Work on design doc and presentation | Work on Design Doc and Presentation. | Work on design doc and presentation
Week 2 | Initial Group Presentation,Design Doc | Retrieve FASTQ file from SRA (beginning of week) + revisit project plan | Revisit project plan + Drop-Seq alignments and QC reads | STAR + revisit project plan
Week 3 | Repo Check #1 | Looking into Seurat (making notes for others) + Presentation | Quantify gene expression with Drop-Seq + Presentation | Retrieve gene expression files + Presentation
Week 4 | 5 min Progress Presentation | Check-in + Seurat | Check-in + Seurat | Check-in + Seurat
Week 5 | Repo Check #2 | MAST + Rough Draft | Presentation + Rough Draft | Presentation + Rough Draft
Week 6 | 5 min Progress Presentation, Rough Draft App Note | Fine-tuning + subsetting + testing code | Fine-tuning + subsetting + testing code | Fine-tuning + subsetting + testing code
Week 7NO CLASS | Repo Check #3 | All final materials | All final materials | All final materials
Week 8 | Final Presentation,Final Project code,Final Application Note | Materials due Friday 4:15pm | Materials due Friday 4:15pm | Materials due Friday 4:15pm

</div><!--EndFragment-->
</body>
</html>


