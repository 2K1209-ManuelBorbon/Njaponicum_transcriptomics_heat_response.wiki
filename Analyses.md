## Data Quality Control & Preprocessing Pipeline
This page outlines the preprocessing and quality control workflow used to the raw sequencing data for later uses in the project. It accounts for short-read Illumina data, Hi-C data and long-read Nanopore data.

## Overview
The raw data went QC and trimming to ensure high-quality input for downstream assembly and analysis. Tools used for this purpose include **FastQC** and **Trimmomatic**.

## 1. Illumina & HI-C Data Processing
FastQC is used to evaluate the raw quality of both standard illumina and Hi-C datasets. The metrics focused on:
* GC content
* Adapter contamination
* Per-base sequence quality

Command example:
`fastqc chr3_hiC_R1.fastq.gz -o fastqc_raw/`
`fastqc chr3_illumina_R1.fastq.gz -o fastqc_raw/`

## 2. Trimming - Trimmomatic
To remove adapters, low quality bases and artifacts in both Illumina and Hi-C reads, I used Trimmomatic.
**Trimmomatic parameters:**
* _LEADING:_ 3
* _TRAILING:_ 3
* _SLIDINGWINDOW:_ 4:15
* _MINLEN:_ 36

Command example - Illumina:
`trimmomatic PE \
        $WORK_DIR/chr3_illumina_R1_trimmed_unpaired.fastq.gz \
        $WORK_DIR/chr3_illumina_R2_trimmed_unpaired.fastq.gz \
        ILLUMINACLIP:$TRIMMOMATIC:2:30:10:2:True \
        LEADING:3 TRAILING:3 \
        SLIDINGWINDOW:4:15 MINLEN:36`

***
## Nanopore Data Processing
## Nanopore Data Was Alaready Cleaned
No additiional trimming or filtering was performed to the Nanopore long-reads as it was provided already cleaned.