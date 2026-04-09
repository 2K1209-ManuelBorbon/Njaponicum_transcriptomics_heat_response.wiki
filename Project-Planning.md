## Contents
- [Overview](#Overview)
- [Goals](#Goals)
- [Data](#Data-description)
- [Software and analyses](#Software-and-analyses)
- [Time frame](#Time-frame)
- [Data management](#Data-management)
- [References](#References)

## Overview
_Niphotrichum japonicum_ is a bryophyte that can survive long periods of time under conditions of heat and drought stress. Therefore, the aim of this project is to _de novo_ assembled the chromosome 3 of _Niphotrichum japonicum_, it was preferred to focus on chromosome 3 due to lack of time and resources to identify heat-responsive genes. The data will be retrieved form the paper by Zhou et al. (2023), and it consists of genomic data (Illumina short-reads, Nanopore long-reads, Hi-C proximity-ligation reads, and RNA-seq) retrieved from the gametophytes exposed at 42°C for 1h, 3h, 6h and 12h with three replicates per time point.

## Goals
* Assemble chromosome 3 from _Niphotrichum japonicum_ using genomic data
* Evaluate expression data to determine the heat-responsive genes.

## Data description
| Name| Description| 
| --- | --- | --- |
| `CRA011577` | RNA clean reads of Niphotrichum japonicum| 
| `CRA011577` | RNA clean reads of Niphotrichum japonicum| 
| `CRA011577` | RNA clean reads of Niphotrichum japonicum| 
## Software and analyses
Here you can find all software and planned analyses for the project. To see more information like tested parameters, redirect to each of the analyses stages READ.ME file.

### Data preprocessing

Data for chromosome 3 will be retrieved from the "Data availability statement" section in the paper by Zhou et al. (2023).

- **FAST QC** [2]  
  Version: 0.12.1-Java-11  
  Reason: This tool is used to know the quality of the data raw sequence data and to detect early problems. Its output is going to be report including graphs and summaries  
  Input: FastaQ format files by default. It can also open BAM/SAM files.  
  Output: One HTML file and one zip archive.  

- **Trimmomatic** [3]  
  Version: 0.39-Java-17  
  Reason: It performs trimming of Illumina pair-end and single-end data, which helps to improve quality of the data.  
  Input: One Fasta file  
  Output: One Fasta file.  

### Genome Assembly

Multiple assemblers will be tested and evaluated. At first, default parameters will be used but if the evaluation doesn't seem sufficient parameters will be changed.

- **Flye** [4]  
  Version: 2.9.6-GCC-13.3.0  
  Reason: This tool uses an algorithm of repeating graph as a core data structure, which I suspect it will be helpful for larger genomes. Additionally, its inputs are FASTA or FASTAQ files and can manage low quality reads.  
  Input: One Fasta or FastaQ file, uncompressed or compressed with gz  
  Output: One Fasta file.  

- **Canu** [5]  
  Version: 2.3-GCCcore-13.3.0-Java-11    
  Reason: This software is design to assemble reads from Nanopore (long-reads) by computing contigs.   
  Input: One Fasta or FastaQ file, or both.  
  Output: One .report file, trimmedReads.fasta.gz, .correctedReads.fasta.gz, .contigs.fasta, .unassembled.fasta, .contigs.layout, .contigs.layout.readToTig and .contigs.layout.tigInfo  

### Genome Evaluation

- **Busco** [8]  
  Version: 5.8.2-gfbf-2024a  
  Reason: This tool is used for evaluating the genome assembly. It will output the completeness in terms of gene content of a genome assembly, dividing it into categories.s   
  Input: One Fasta or protein fasta file.  
  Output: 2 summary docs (.json and .txt), 2 folders one containing the log and the other one labelled run. Run contains 2 short summaries (.json and .txt) and 8 files detailing different parts of the run.

### Annotation
- **BRAKER2** [9] [10]  
  Version: 3.0.8-foss-2024a  
  Reason: This is a tool for whole genome annotation software which uses BRAKER  
  Input: 2 files, one .BAM file and .fasta file.  
  Output: 1 .gtf file

### Mapping
- **BWA** [11]  
  Version: 0.7.18-GCCcore-13.3.0  
  Reason: The purpose of mapping is to relate the short sequence files to the assembly. This tool is suitable for large genomes  
  Input: 1 Illumina 1.3+ read format (quality equals ASCII-64)  
  Output: 1 .SAM file

- **Pilon** [6]  
  Version: 1.24-Java-17  
  Reason: The assembly will be improved using Illumina short reads.  
  Input: 1 Fasta file and 2 or more BAM files    
  Output: 1 Fasta File and a optional VCF file

### Differential Expression and gene enrichment analysis
- **Deseq2** [13]  
  Reason: Library in R that can be used to detect differentially expressed genes. Therefore an R script will be written to perform the analyses. 

- **rrvgo** [14]  
  Reason: The gene enrichment analyses will be performed using an R script with the library **rrvgo**

### Protein clustering
- **Orthofinder** [12]  
  Version: 2.5.5-foss-2024a  
  Reason: The point of this software is to analyze and find orthologues and orthogroups  
  Input: 1 Fasta file with amino acid sequences.    
  Output: Several files describing orthologues and orthogroups. Relating orthogroups it creates 3 files, 2 .csv and 1 .txt, 2 count based files, one .txt and .csv, and 3 files about orthogroup statistics in a .csv format.
## Time frame
This time accounts for estimated amount of time dedicated to each task and the amount of time it will take running. The format for "Deadline" is the following dd-mm-yy.
| Phase| Time duration | Deadline |
| --- | --- | --- |
| `Project Planning` | 4h | 10-04-2026 |
| `Data preprocessing` | 3h | 15-04-2026 |
| `Genome assembly` | 15h per software | 16-04-2026 |
| `Genome polishing` | 10h  | 21-04-2026 |
| `Assembly evaluation` | 13 hours | 21-04-2026 |
| `Annotation` | 3h | 05-05-2026 |
| `Mapping` | 3h | 11-05-2026 |
| `Differential Expression and gene enrichment analysis` | 2h | 19-05-2026 |
| `Protein clustering` | 2h | 21-05-2026 |

## Data management

## References

<p>[1] Zhou, X., Peng, T., Zeng, Y., Cai, Y., Zuo, Q., Zhang, L., Dong, S., & Liu, Y. (2023). Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Frontiers in Plant Science, 14, 1271357. https://doi.org/10.3389/fpls.2023.1271357 <br>
[2] Babraham Bioinformatics - FastQC A Quality Control tool for High Throughput Sequence Data. (n.d.). https://www.bioinformatics.babraham.ac.uk/projects/fastqc/ <br>
[3] Parsons, I. (2025, December 23). Trimmomatic – Fast NGS Read Trimming Tool. Trimmomatic. https://trimmomatic.com/ <br>
[4] Mikolmogorov. (n.d.). Flye/docs/USAGE.md at flye · mikolmogorov/Flye. GitHub. https://github.com/mikolmogorov/Flye/blob/flye/docs/USAGE.md#quickusage <br>
[5] Canu Tutorial — canu 2.2 documentation. (n.d.). https://canu.readthedocs.io/en/latest/tutorial.html <br>
[6] Bruce J. Walker, Thomas Abeel, Terrance Shea, Margaret Priest, Amr Abouelliel, Sharadha Sakthikumar, Christina A. Cuomo, Qiandong Zeng, Jennifer Wortman, Sarah K. Young, Ashlee M. Earl (2014) Pilon: An Integrated Tool for Comprehensive Microbial Variant Detection and Genome Assembly Improvement. PLoS ONE 9(11): e112963. doi:10.1371/journal.pone.0112963 <br>
[7] Ryan Poplin, Pi-Chuan Chang, David Alexander, Scott Schwartz, Thomas Colthurst, Alexander Ku, Dan Newburger, Jojo Dijamco, Nam Nguyen, Pegah T. Afshar, Sam S. Gross, Lizzie Dorfman, Cory Y. McLean, and Mark A. DePristo.A universal SNP and small-indel variant caller using deep neural networks. Nature Biotechnology 36, 983–987 (2018). <br>
[8] Mosè Manni, Matthew R Berkeley, Mathieu Seppey, Felipe A Simão, Evgeny M Zdobnov, BUSCO Update: Novel and Streamlined Workflows along with Broader and Deeper Phylogenetic Coverage for Scoring of Eukaryotic, Prokaryotic, and Viral Genomes . Molecular Biology and Evolution, Volume 38, Issue 10, October 2021, Pages 4647–4654 <br>
[9] Stanke, M., Diekhans, M., Baertsch, R. and Haussler, D. (2008). Using native and syntenically mapped cDNA alignments to improve de novo gene finding. Bioinformatics, doi: 10.1093/bioinformatics/btn013. <br>
[10] Stanke. M., Schöffmann, O., Morgenstern, B. and Waack, S. (2006). Gene prediction in eukaryotes with a generalized hidden Markov model that uses hints from external sources. BMC Bioinformatics 7, 62 <br>
[11] Li H. and Durbin R. (2009) Fast and accurate short read alignment with Burrows-Wheeler transform. Bioinformatics, 25, 1754-1760. [PMID: 19451168] <br>
[12] Emms, D.M. and Kelly, S. (2015) OrthoFinder: solving fundamental biases in whole genome comparisons dramatically improves orthogroup inference accuracy, Genome Biology 16:157 <br>
[13] Love, M.I., Huber, W., Anders, S. (2014) Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome Biology, 15:550. https://doi.org/10.1186/s13059-014-0550-8 <br>
[14] Sayols, S (2023). rrvgo: a Bioconductor package for interpreting lists of Gene Ontology terms. microPublication Biology. 10.17912/micropub.biology.000811
</p>