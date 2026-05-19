# Genome Assembly
This page describes the genome assembly process using the softwares Flye and Canu starting from Nanopore reads.
## Input Data
* Sequencing technology: Oxford Nanopore
* Input format: FASTQ or FASTA

***
## Assemblers
### Flye
Is a de novo assembler for long read sequencing data optimized for Oxford Nanopore and PacBio reads. It assembles the genome using the repeat graph data structure which tolerates higher error rates.

Example command:
`flye --nano-raw $DATA -g 16m -o $WORK_DIR`

### Canu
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