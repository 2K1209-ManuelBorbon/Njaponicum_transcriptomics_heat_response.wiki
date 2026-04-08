## Contents
- [Overview](#Overview)
- [Software and analyses](#Software-and-analyses)
- [Time frame](#Time-frame)
- [Data management](#Data-management)
- [References](#References)

## Overview
_Niphotrichum japonicum_ is a bryophyte that can survive long periods of time under conditions of heat and drought stress. Therefore, the aim of this project is to _de novo_ assembled the chromosome 3 of _Niphotrichum japonicum_, it was preferred to focus on chromosome 3 due to lack of time and resources to identify heat-responsive genes. The data will be retrieved form the paper by Zhou et al. (2023), and it consists of genomic data (Illumina short-reads, Nanopore long-reads, Hi-C proximity-ligation reads, and RNA-seq) retrieved from the gametophytes exposed at 42°C for 1h, 3h, 6h and 12h with three replicates per time point.
## Software and analyses
Here you can find all software and planned analyses for the project. To see more information like tested parameters, redirect to each of the analyses stages READ.ME file.
### Data preprocessing
Data for chromosome 3 will be retrieved from the "Data availability statement" section in the paper by Zhou et al. (2023).
- FAST QC
Version: 0.12.1-Java-11
Reason: This tool is used to know the quality of the data raw sequence data and to detect early problems. Its output is going to be report including graphs and summaries[2]
- Trimmomatic
Version: 0.39-Java-17
Reason: It performs trimming of Illumina pair-end and single-end data, which helps to improve quality of the data.
### Genome assembly
Multiple assemblers will be tested and evaluated. At first, default parameters will be used but if the evaluation doesn't seem sufficient parameters will be changed. 
- Flye
Version: 2.9.6-GCC-13.3.0
Reason: This tool uses an algorithm of repeating graph as a core data structure, which I suspect it will be helpful for larger genomes. Additionally, its inputs  are FASTA or FASTAQ files and can manage low quality reads. [4] 
- Canu
Version: 2.3-GCCcore-13.3.0-Java-11
Reason: This software is design to assemble reads from Nanopore (long-reads) by computing contigs. [5]
-Pilon
Version: 1.24-Java-17
Reason: The assembly will be improve via this [6]
-DeepVariant
Version:
Reason:
As the data is already cleaned, trimming is not a requirement for the assembly of chromosome 3. The software of choice is **Flye**, but different softwares like Canu, Pilon, or deepvariant will be used to determine the quality of the final chromosome 3 assembly. Additionally, the RNA assembly  will be done using **Trinity** and the Scaffolding assembly by **Yahs**.
### Assembly evaluation
**BUSCO** is the software use to plan evaluate the different assemblies. 
### Annotation
**BRAKER2**  is the software use to annotate the genes
### Mapping
**BWA** is the preferred software for alignments.
### Differential Expression and gene enrichment analysis
**Deseq2** is a library in R that can be used to detect diferentially expressed genes. Therefore an R script will be written to perform the analyses. Likewise, the gene enrichment analyses will be performed using an R script with the library **rrvgo**
### Protein clustering
**Orthofinder** is the preferred option
## Time frame
### Genome assembly
Depending on the amount of assembly software used, usually it hovers around the 15 hours per software. The scaffolding will only take around 1 hour and the RNA assembly around 6 hours
### Assembly evaluation
BUSCO usually takes around 9 hours
### Annotation
Around half an hour to complete
### Mapping
Around 1 hour
### Differential Expression and gene enrichment analysis
Usually scripts in R do not take that long to run, so an estimate of 10 mins for both analyses is enough.
### Protein clustering
Orthofinder takes around 20 mins.
## Data management

## References
[1] Zhou, X., Peng, T., Zeng, Y., Cai, Y., Zuo, Q., Zhang, L., Dong, S., & Liu, Y. (2023). Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Frontiers in Plant Science, 14, 1271357. https://doi.org/10.3389/fpls.2023.1271357
[2] Babraham Bioinformatics - FastQC A Quality Control tool for High Throughput Sequence Data. (n.d.). https://www.bioinformatics.babraham.ac.uk/projects/fastqc/
[3] Parsons, I. (2025, December 23). Trimmomatic – Fast NGS Read Trimming Tool. Trimmomatic. https://trimmomatic.com/
[4] Mikolmogorov. (n.d.). Flye/docs/USAGE.md at flye · mikolmogorov/Flye. GitHub. https://github.com/mikolmogorov/Flye/blob/flye/docs/USAGE.md#quickusage
[5] Canu Tutorial — canu 2.2 documentation. (n.d.). https://canu.readthedocs.io/en/latest/tutorial.html
[6] bruce J. Walker, Thomas Abeel, Terrance Shea, Margaret Priest, Amr Abouelliel, Sharadha Sakthikumar, Christina A. Cuomo, Qiandong Zeng, Jennifer Wortman, Sarah K. Young, Ashlee M. Earl (2014) Pilon: An Integrated Tool for Comprehensive Microbial Variant Detection and Genome Assembly Improvement. PLoS ONE 9(11): e112963. doi:10.1371/journal.pone.0112963