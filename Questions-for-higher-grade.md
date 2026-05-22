
# Questions for grade 4
## Reads quality control
**1. How is the quality of your data?**
Data seems to be of good quality. After the running the QC we can assure it is free of adapters ensuring completeness and accuracy. Additionally, all information relevant to the study is saved once (genomic & transcriptomic data) so data is consolidated. Finally, data is relevant for the study so no files and data is stored that won't be processed.

**2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?**
FastQC is optimized for short reads, not Nanopore reads (another reason for which FastQC wasn't used to analyze Nanopore reads). Though it is essential to understand that Nanopore reads have a higher error rate than short reads, this could influence downstream assays.

## Reads preprocessing

**3. How many reads have been discarded after trimming?**

They dropped 6767, so the input reads that survived where 20737992 for both forward and reversed.

**4. How can this affect your future analyses and results?**
It is important that bias is not introduced, for example reducing certain nucleotide over other ones, disproportionally trim different conditions or reads. Bias could affect later on the line when analyzing expression and differentially expressed genes.

**5. How is the quality of your data after trimming?**
The short reads after trimming show an slight improvement, probably related to taking out some adapters that were left. 

**6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?**
Most of the parameters were chosen to be flexible with the trimming process, leading and trailing refer to the start and the end of the short reads. Another important parameter is "Milen" which I used 36 because if increased I may run into problems analyzing DEGs later on the line as they will polished the assembly in different spots, in case a reads is less than 36 is just discarded.

**7. What information can you get from the plots and reports given by the assembler (if you get any)**

Mostly you can get information summarizing the assembly. Stats like N50, number of contigs, size of the genome or number of bp can be found in the output files (e.g canu.report)

**8. What intermediate steps generate informative output about the assembly?**

Canu, for example, has trimming for Nanopore reads incorporate so as an intermediate steps it produces a report of the trimming. It also outuput files relating to the overlap and a .gfa file

**9. How many contigs do you expect? How many do you obtain?**

In a perfect world, I would like to get an assembly with 1-5 contigs (or with as fewer contigs as possible). In my case the best assembly produce 44 contigs.


**10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?**

I didn't get the same result for different assemblers, likely because the algorithms behind the assemblers. Also we can see difference in how the assemblers handle repetitive regions, Canu is more reserved when eliminating them while Flye collapsed them.

**11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?**

K-mers are strings of length k of a particular read. A smaller k-mer is more sensitive to correction, while a larger one is less sensitive. Also, a small k-mer can connect with more reads while a longer one can't.

**12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

Canu is one of the assemblers that does step correction. This is done to correct sequencing errors, in this case the Canu assembly shows 1 less stop codon than the Flye one, suggesting that this correction solved 1 error.


**13 .How does your assembly compare with the reference assembly? What could have caused the differences?**
There is no reference available for chromosome 3 of _Niphotrichum_japonicum_, but from the scores retrieved from BUSCO and QUAST it is clear which assembly is better. Differences can be explained by the method each assemblers uses, the intermediate steps they use and the parameters used by the user.

**14. Do you think your assembly is better/worse than the public one?**
There is no reference assembly for chromosome 3, as the paper used as a reference performed a whole genome sequence.


**15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?**

EggNOGmapper detects features like GO terms, KEGG Orthology, PFAM domains,among other. This are very trustworthy annotations, specially KEGG Orthology as it is a curated database and PFAM domains which are based in very sensitive Hidden Markov Models.

**16. How can you evaluate the quality of the obtained functional annotation?**
There are different ways to evaluate a functional annotation, one way is to compare the annotated genes with hypothetical proteins. If there are proportionally more annotated genes than hypothetical proteins it is a good sign of it. 

**17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**
Of course the amount of features count is way less than the author's, as we are analyzing only 1 chromosome and not the whole genome.

| Aspect | Chromosome 3 only |
|--------|-------------------------------|
| **Total features** | 1,909 genes |
| **Annotation rate** | ~90% |
| **Hypothetical proteins** | 2% |


**18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**
50 are selected as hypothetical or uncharacterized. This means the quality of the assembly is very high and the annotation is also high. To address this we can use BLAST to see the proteins it produces or check their KEGG or PFAM domains.


**19. What percentage of your reads map back to your contigs? Why do you think that is?**

| Sample | Reads mapped to Chr3 |
|--------|---------------------|
| Control_1 | 3,235,046 |
| Control_2 | 2,904,215 |
| Control_3 | 3,098,802 |
| Heat_1 | 3,029,185 |
| Heat_2 | 2,955,634 |
| Heat_3 | 3,301,448 |

Considering we are working with a non model organism, a mapping rate of ~9% is expected. Despite the low mapping rate DEGs were found.

**20. What do you interpret from your read coverage differences across the genome?**

Mapping the RNA data only to chromosome 3 may lead to bias, as we may not encounter the whole genes responsible for the response to heat stress. 


**21. Do you see big differences between replicates?**
No, between treatments there is no substantial differences.


**22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?**

<img width="1195" height="714" alt="image" src="https://github.com/user-attachments/assets/d3a50b20-adf8-44fc-b8c6-4d31c9e5438c" />

In this plot we can see that the threshold to determine that a gene has a confidence of being expressed is at 100 counts, the "L" shaped we see in here is normal for a log10 transformation. Most importantly we see that there is a moderate to high expression across more than 150 genes.

**23. If your expression results differ from those in the published article, why could it be?**
The difference in expression can be due to the fact that I didn't did a whole de novo assembly. Therefore it may vere well be that genes related to heat stress are located in other chromosomes. Also in the article they analyze several heat temperatures and conditions, giving multiple RNA mappings and in this case I use only 1 treatment and a control.

**24. How do the different samples and replicates cluster together?**
There is a difference between both groups (Control vs treated) and is a good sign that replicates cluster together.

**25. How did you sort your differential expression results? Why?**
I sorted by adjusted p-value. This is because I wanted to analyze only significant genes in DEG. Additionally, I added a log2 fold change to measure the biological magnitude and normalize.

**26. Do you need a normalization step? What would you normalize against? Does DESeq do it?**
Yes, we need a normalization step. Fortunately, DESeq2 does this as it helps to account for bias, different amount of reads per sample, or variation within samples.

**27. What would you do to increase the statistical power of your expression analysis?**
From a methodology standpoint, increasing replicates is helpful though it comes with increase in costs. We can change different threshold like p-values or adjusted p-values. An important consideration could be de novo assemblying the whole genome, but this comes with an increase in time and costs.


# Extra analyses questions
## Hi-C assay
**What major limitation of short reads does Nanopore overcome?**

Repetitive regions. Usually repetitive regions are longer than the range a short read is, Nanopore doesn't have to deal with this problem as it has a bigger range of kb.

**How can you tell from Hi-C data if two parts of a chromosome have been joined together in**

Hi-C data creates more reads when two regions are really close together. Therefore we expect to see a lot of interactions.

**What if you try to assemble a scaffold using Hi-C data alone?**

Ideally Hi-C data is used to polish an assembly as it does not provide information on the sequence itself but physical proximity.

**What is the size of the largest contig in your assembly with Hi-C data? How does it compare to your assembly without Hi-C data?**

The largest contig is: 2,874,048. This is around 1 MB bigger than the assembly without polishing with YaHS. Interestingly the amount of contigs stay the same.

## Merqury Assay
**What is a k-mer and why is it useful in assembling genomes?**
K mer is a string of k length from a DNA sequence. They are useful because different assemblers can us k-mers ini a DE Brujin graph to assemble a genome by finding the overlap between them.


**What does your k-mer distribution look like? Is it different from your expectations?**

<img width="450" height="375" alt="image" src="https://github.com/user-attachments/assets/8745276b-b54b-43b9-888d-5c3a5ce7fd47" />

I think this makes sense graph makes sense. From the 2 distributions we see the gray line represents k-mers that were not present in the Illumina reads and the redo one k-mers that did. This overall, can be related to how Pilon works. The polishing was done with short Illumina reads, and Merqury also uses this reads to avoid biased. Therefore we expect to see a similar coverage and the peak of our  distribution

**Why does Merqury use raw reads and not the assembly as “ground truth”?**
Assemblers can make mistakes, and their assembly can also be a biased by the algorithm behind it. Using the raw reads we can validate to a certain point and obtain measures on how long the k-mers were, if there were any k-mers missing, or the coverage.

**Why is choosing k important?**
Choosing a good k length can determine how fragmented or the amount of missamblies are present. A small k length makes it hard to differentiate so missasemblies happen, and a big one is too restrictive so it becomes fragmented. Usually, assemblers test various k-mer sizes.

##RRVGO
** Choose one significantly enriched GO term and identify genes from your dataset that contributed to its enrichment.**

One of the regions that was enriched was: ribonucleoprotein complex , with the genes: g1238/g1466/g1479/g1787/g1832/g2002/g2004/g2321/g2476/g2485/g2501/g592/g798/g997/g998/g999. With a p value and a adjusted p value of 7.1468023403444e-05 (p-value), 0.0248470494699307 (p-adjusted).

**Find a GO term with many annotated genes that wasn't significantly enriched. Explain why.**

RNA splicing, via transesterification reactions was one of the GO terms that wasn't significantly enriched, with 13 genes. This may happen due to it not being a node in the tree really frequented by other terms during the enrichment as it can be described by other broader term that really was visited by more other terms.

** Which GO term had the lowest adjusted p-value? How does it compare to the non-adjusted p-value? How would you explain the change?**

The lowest GO term in terms of p-adj value is obsolete cytosolic part (0.0119910982905515). The original p-value is: 1.14967385336064e-05. This difference can be explained by the methods used to calculate adjusted p-values. They utilize correction like Bonferroni or Benjamini and Hochberg method. This is done as method to select relevant features.