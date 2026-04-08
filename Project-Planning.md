## Contents
- [Overview](#Overview)
- [Software and analyses](#Software-and-analyses)
- [Time frame](#Time-frame)
- [Data management](#Data-management)
- [References](#References)

## Overview
_Niphotrichum japonicum_ is a bryophyte that can survive long periods of time under conditions of heat and drought stress. Therefore, the aim of this project is to _de novo_ assembled the chromosome 3 of _Niphotrichum japonicum_, it was preferred to focus on chromosome 3 due to lack of time and resources to identify heat-responsive genes. The data will be retrieved form the paper by Zhou et al. (2023), and it consists of genomic data (Illumina short-reads, Nanopore long-reads, Hi-C proximity-ligation reads, and RNA-seq) retrieved from the gametophytes exposed at 42°C for 1h, 3h, 6h and 12h with three replicates per time point.
## Software and analyses
### Genome assembly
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
Zhou, X., Peng, T., Zeng, Y., Cai, Y., Zuo, Q., Zhang, L., Dong, S., & Liu, Y. (2023). Chromosome-level genome assembly of Niphotrichum japonicum provides new insights into heat stress responses in mosses. Frontiers in Plant Science, 14, 1271357. https://doi.org/10.3389/fpls.2023.1271357
