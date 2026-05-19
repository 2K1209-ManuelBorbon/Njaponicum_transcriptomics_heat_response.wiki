# Genome Polishing
Polishing is done with Illumina short reads to correct errors in the assembly while the scaffolding orders contigs into their 3D scale (chromosome-scale). The softwares used are Pilon and YaHS.

## Polishing with Pilon

****Input data****
* Sequencing technology: Illumina short reads
* Draft assembly: in FASTA format
* Read alignment: BAM (sorted & indexed)

Workflow example:

``bwa mem -t 2 -M -R "@RG\tID:chr3\tSM:sample\tLB:lib\tPL:ILLUMINA" \``
    ``$FLYE_ASSEMLY \``
    ``$SHORT_READS/chr3_illumina_R1_trimmed_paired.fastq.gz \``
    ``$SHORT_READS/chr3_illumina_R2_trimmed_paired.fastq.gz \``
    ``> chr3_aligned.sam``

``echo "Converting to BAM file,sorting and indexing..."``
``samtools view -Sb chr3_aligned.sam | samtools sort -o chr3_aligned.sorted.bam``
``samtools index chr3_aligned.sorted.bam``

``# Run Pilon``
``pilon \``
    ``--genome $FLYE_ASSEMBLY \``
    ``--frags $BWA_file/chr3_aligned.sorted.bam \``
    ``--output pilon_polished \``
    ``--outdir $WORK_DIR \``
    ``--threads 2 \``
    ``--fix all``

## Key parameters
| Parameter| Purpose|
| --- | --- |
| `--fix all` | Correct all issue types (SNPs, gaps, misassemblies) |
| `-R` | Makes it easier to distinguish between samples for samtools |
| `-M` | In case a read is mapped twice in the genome|