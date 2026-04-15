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
| --- | --- |
| `CRA011577` | RNA clean reads of Niphotrichum japonicum| 
| `CRA011557` | Hi-C clean reads of Niphotrichum japonicum| 
| `CRA011558` | Nanopore raw reads of Niphotrichum japonicum|
| `CRA011555` | Illumina clean reads of Niphotrichum japonicum| 

## Software and analyses
Here you can find all software and planned analyses for the project. To see more information like tested parameters, redirect to each of the analyses stages READ.ME file.

| Process | Software | Type of input data | Type of output data |
| --- | --- | --- | --- |
| Data preprocessing (Quality control) | FAST QC | FastaQ format files (can also open BAM/SAM) | One HTML file and one zip archive |
| Data preprocessing (Trimming) | Trimmomatic | 2 Fasta file | 4 Fasta file, but for next analyses only the paired ones will be considered |
| Genome Assembly | Flye | One Fasta or FastaQ file (uncompressed or compressed with gz) | One Fasta file |
| Genome Assembly | Canu | One Fasta or FastaQ file, or both | One .report file, trimmedReads.fasta.gz, .correctedReads.fasta.gz, .contigs.fasta, .unassembled.fasta, .contigs.layout, .contigs.layout.readToTig, .contigs.layout.tigInfo |
| Genome Masking| RepeatMasker | One Fasta | 3 files, 1 containing interspersed or simple repeats have been masked|
| Assembly scaffolding| Yahs | One Fasta and one BAM file | A Fasta file and several AGP files|
| RNA assembly | Trinity| 1 Fasta or Fastq file | A Fasta file |
| Genome Evaluation | Merqury| One assembly fasta file | Several files detailing metrics about the assembly |
| Genome Evaluation | Busco | One Fasta or protein fasta file | 2 summary docs (.json and .txt), 2 folders (one log, one labelled "run" containing 2 short summaries and 8 detail files) |
| Genome Evaluation | Quast| One assembly in Fasta format | Several files detailing the metrics of the assembly |
| Annotation (structural)| BRAKER2 | One .BAM file and one .fasta file | One .gtf file |
| Annotation (functinal) | eggNOG-mapper | One .fasta file | Several files detailing annotation, predictef sequences by CDS, GFF predicted from CDS, sequences without annotation, among others|
| Mapping | BWA | Illumina 1.3+ read format (quality equals ASCII-64) | One .SAM file |
| Mapping (Improvement) | Pilon | One Fasta file and 2 or more BAM files | One Fasta file and an optional VCF file |
| Differential Expression | Deseq2 (R library) | Count data / expression data (from R script) | List of differentially expressed genes |
| Gene Enrichment Analysis | rrvgo (R library) | Gene lists / GO terms (from R script) | Reduced GO term sets and semantic similarity results |
| Protein clustering | Orthofinder | One Fasta file with amino acid sequences | Several files: orthologues/orthogroups (2 .csv, 1 .txt), count files (1 .txt, 1 .csv), orthogroup statistics (3 .csv) |


## Time frame
This time accounts for estimated amount of time dedicated to each task and the amount of time it will take running. The format for "Deadline" is the following dd-mm-yy.
| Phase| Time duration | Deadline |
| --- | --- | --- |
| `Project Planning` | 4h | 10-04-2026 |
| `Data preprocessing` | 3h | 15-04-2026 |
| `Genome assembly` | 35h per software | 16-04-2026 |
| `Genome polishing` | 10h  | 21-04-2026 |
| `Assembly scaffollding` | 2h | 21-04-2026 |
| `RNA assembly` | 7h  | 21-04-2026 |
| `Assembly evaluation` | 13 hours | 21-04-2026 |
| `Annotation (structural and functional)` | 6h | 05-05-2026 |
| `Mapping` | 3h | 11-05-2026 |
| `Differential Expression and gene enrichment analysis` | 2h | 19-05-2026 |
| `Protein clustering` | 2h | 21-05-2026 |

## Data management

### Working directory structure

```
~/Genome_Analysis/Njaponicum_transcriptomics_heat_response/
├── analyses/
│   ├── 01_preprocessing/
│   │   ├── fastqc_raw/
│   │   ├── fastqc_trim/
│   │   └── trimmomatic/
│   ├── 02_genome_assembly/
│   │   ├── flye/
│   │   └── canu/
│   ├── 03_polishing/
│   │   └── pilon/
│   ├── 04_evaluation/
│   │   └── busco/
│   ├── 05_annotation/
│   │   └── braker2/
│   ├── 06_mapping/
│   │   └── bwa/
│   ├── 07_expression/
│   │   ├── deseq2/
│   │   └── rrvgo/
│   └── 08_protein_clustering/
│       └── orthofinder/
└── data/
    ├── metadata/
    │   └── sample_info.tsv
    ├── raw_data/ -> symbolic link, data won't be storaged in this github directory
    │   ├── illumina/
    │   ├── nanopore/
    │   ├── hic/
    │   └── rnaseq/
    ├── trimmed_data/
    └── assembled_genome/
```

### File name convention
* Raw data: Keep original GSA accession names (e.g., CRA011577.fastq.gz)

* Trimmed data: {GSA accession name}.trimmed.fastq.gz

* Assemblies: chromosome3.flye.fasta, chromosome3.canu.fasta

* Evaluations: busco_chromosome3_short_summary.txt

* Expression results: deseq2_heat_timepoints.csv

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
[14] Sayols, S (2023). rrvgo: a Bioconductor package for interpreting lists of Gene Ontology terms. microPublication Biology. 10.17912/micropub.biology.000811 <br>
[15] Chenxi Zhou, Shane A. McCarthy, Richard Durbin. YaHS: yet another Hi-C scaffolding tool. Bioinformatics, 39(1), btac808. <br>
[16] Alexey Gurevich, Vladislav Saveliev, Nikolay Vyahhi and Glenn Tesler,
QUAST: quality assessment tool for genome assemblies, Bioinformatics (2013) 29 (8): 1072-1075. doi: 10.1093/bioinformatics/btt086](http://dx.doi.org/10.1093/bioinformatics/btt086 <br>
[17] eggNOG-mapper v2: functional annotation, orthology assignments, and domain 
    prediction at the metagenomic scale. Carlos P. Cantalapiedra, 
    Ana Hernandez-Plaza, Ivica Letunic, Peer Bork, Jaime Huerta-Cepas. 2021.
    Molecular Biology and Evolution, msab293, https://doi.org/10.1093/molbev/msab293 <br>
[18] eggNOG 5.0: a hierarchical, functionally and phylogenetically annotated
    orthology resource based on 5090 organisms and 2502 viruses. Jaime
    Huerta-Cepas, Damian Szklarczyk, Davide Heller, Ana Hernández-Plaza, Sofia
    K Forslund, Helen Cook, Daniel R Mende, Ivica Letunic, Thomas Rattei, Lars
    J Jensen, Christian von Mering, Peer Bork Nucleic Acids Res. 2019 Jan 8;
    47(Database issue): D309–D314. doi: 10.1093/nar/gky1085 
</p>