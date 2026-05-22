
# Questions for grade 4
## Reads quality control
**1. How is the quality of your data?**
Data seems to be of good quality. After the running the QC we can assure it is free of adapters ensuring completeness and accuracy. Additionally, all information relevant to the study is saved once (genomic & transcriptomic data) so data is consolidated. Finally, data is relevant for the study so no files and data is stored that won't be processed.

**2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?**
FastQC is optimized for short reads, not Nanopore reads (another reason for which FastQC wasn't used to analyze Nanopore reads). Though it is essential to understand that Nanopore reads have a higher error rate than short reads, this could influence downstream assays.

## Reads preprocessing

**3. How can this affect your future analyses and results?**
It is important that bias is not introduced, for example reducing certain nucleotide over other ones, disproportionally trim different conditions or reads. Bias could affect later on the line when analyzing expression and differentially expressed genes.

**4. How is the quality of your data after trimming?**
The short reads after trimming show an slight improvement, probably related to taking out some adapters that were left. 

**5. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?**
Most of the parameters were chosen to be flexible with the trimming process, leading and trailing refer to the start and the end of the short reads. Another important parameter is "Milen" which I used 36 because if increased I may run into problems analyzing DEGs later on the line as they will polished the assembly in different spots, in case a reads is less than 36 is just discarded.

**6. What information can you get from the plots and reports given by the assembler (if you get any)**

Mostly you can get information summarizing the assembly. Stats like N50, number of contigs, size of the genome or number of bp can be found in the output files (e.g canu.report)

**7. What intermediate steps generate informative output about the assembly?**

Canu, for example, has trimming for Nanopore reads incorporate so as an intermediate steps it produces a report of the trimming. It also outuput files relating to the overlap and a .gfa file

**8. How many contigs do you expect? How many do you obtain?**

In a perfect world, I would like to get an assembly with 1-5 contigs (or with as fewer contigs as possible). In my case the best assembly produce 44 contigs.


**9. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result and why do you think that is?**

I didn't get the same result for different assemblers, likely because the algorithms behind the assemblers. Also we can see difference in how the assemblers handle repetitive regions, Canu is more reserved when eliminating them while Flye collapsed them.

**10. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?**

K-mers are strings of length k of a particular read. A smaller k-mer is more sensitive to correction, while a larger one is less sensitive. Also, a small k-mer can connect with more reads while a longer one can't.

**11. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

Canu is one of the assemblers that does step correction. This is done to correct sequencing errors, in this case the Canu assembly shows 1 less stop codon than the Flye one, suggesting that this correction solved 1 error.


**12 .How does your assembly compare with the reference assembly? What could have caused the differences?**
There is no reference available for chromosome 3 of _Niphotrichum_japonicum_, but from the scores retrieved from BUSCO and QUAST it is clear which assembly is better. Differences can be explained by the method each assemblers uses, the intermediate steps they use and the parameters used by the user.

**1. Do you think your assembly is better/worse than the public one?**
There is no reference assembly for chromosome 3, as the paper used as a reference performed a whole genome sequence.


# Extra analyses questions
#¤ Hi-C assay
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