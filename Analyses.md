# Data Quality Control & Preprocessing Pipeline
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

# Genome Assembly
This page describes the genome assembly process using the softwares Flye and Canu starting from Nanopore reads.
## Input Data
* Sequencing technology: Oxford Nanopore
* Input format: FASTQ or FASTA

***
## Assemblers
## 1. Flye
Is a de novo assembler for long read sequencing data optimized for Oxford Nanopore and PacBio reads. It assembles the genome using the repeat graph data structure which tolerates higher error rates.

Example command:
`flye --nano-raw $DATA -g 16m -o $WORK_DIR`

## 2. Canu
Canu is an assembler that allows to work with Oxford Nanopore reads. It works by computing the k-mer counts and the finding pairwise overlaps between reads. After it the reads passes through a QC process involving correction and trimming to finalize in the consensus sequence.
**Canuparameters:**
* _maxThreads:_ 2
* _corThreads:_ 2
* _oeaThreads:_ 2
* _cnsThreads:_ 2

Example command:
`canu -p chromosome3_canu \
-d $WORK_DIR \
genomeSize=16m \
-nanopore $DATA \
gridOptions="-A uppmax2026-1-61 -M pelle -t 12:00:00" \
maxThreads=2 \
corThreads=2 \
oeaThreads=2 \
cnsThreads=2 \`