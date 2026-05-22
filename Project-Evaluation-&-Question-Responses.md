# Project Evaluation: Answers to Lab Questions

## Part I: Grade 4 Basic Questions 

### Reads quality control
**1. How is the quality of your data?**<br/>
Overall quality of Illumina paired-end sequences is highly acceptable, with nearly all bases calls having quality scores well above the high quality green mark (Phred > 30). There is a steady decline in base quality scores towards the 3’ end of the reads. This characteristic pattern of quality score deterioration is more prominent and severe for the reverse read (R2) than the forward read (R1).

**2. What can generate the "fails" in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?**<br/>
The fails/warnings that come up in the FastQC analysis are created due to standard technical artifacts within the sequencing process:
* **Low Per Base Sequence Quality** caused due to the degradation of the fluorescent chemistry in the sequencer and the resulting fatigue in the enzymes as the sequencing cycles proceeds. It is mostly seen towards the 3' end, particularly on the R2 strand.
* **Adapter Content:** When the DNA fragments in the library sample are shorter than the read length of the sequencing machine, then the machine will sequence past the actual DNA into the synthetic ligated adapters.
* **Sequence Duplication Levels** caused primarily due to PCR amplification bias while preparing the library.

These types of artifacts may seriously interfere with downstream bioinformatics pipelines. Low-quality bases may be interpreted as biological mutations, thus resulting in a false-positive high rate of SNP identification. Additionally, presence of adapters without trimming may interfere with assembly procedures, producing gaps between contigs or inability to map to a reference genome. This was the main reason why I had to trim the reads with Trimmomatic, since quality degradation was highly pronounced for the 3'-ends of the reverse reads.

### Reads Preprocessing
**3. How many reads have been discarded after trimming?**<br/>
Out of the total of 1,666,667 pairs that were initially read, 701 pairs (0.04%) were entirely removed due to failure by both reads in meeting the quality criteria. In addition to this, 70,562 reverse reads were removed (the forward reads survived, constituting 4.23%), while 444 forward reads were removed (the reverse reads survived, constituting 0.03%). In essence, the vast majority of the data were kept, which amounted to 1,594,960 pairs.

**4. How can this affect your future analyses and results?**<br/>
It is important to filter out such poor bases and sequences because doing so will prevent the assembler like SPAdes from creating false contigs, adding artificial errors to the sequence, or breaking at incorrect places when constructing an assembly graph. For alignment purposes, filtering out that bases makes sure that the sequence is aligned to the correct location on the genome.

**5. How is the quality of your data after trimming?**<br/>
The post-trimming quality of the data is very strong. The application of Trimmomatic to the sequence has ensured that the falling quality at the end of the 3' sequences, which was very obvious in the case of the reverse reads, has been successfully removed.

**6. What quality threshold did you choose for the leading/trailing/slidingwindow parameters, and why?**<br/>
The parameters selected were `SLIDINGWINDOW:4:15` and `MINLEN:36` (without any mention of `LEADING` or `TRAILING`).

With `SLIDINGWINDOW:4:15`, the program will move a sliding window across the sequence with 4 bases at a time. At the end of the sequence, the program will trim away the trailing bases from that point onwards where the average quality falls below 15 (around 96.8% accuracy of base calls). This is an optimal value that allows for removal of low-quality ends of sequences without discarding too much data (95.70% of pairs retained).

`MINLEN:36` ensures that all trimmed sequences with less than 36 bases are entirely removed from consideration. Short reads will lead to ambiguous mapping on the reference genome and result in spurious branches.

### Genome and Metagenome Assembly
**7. What information can you get from the plots and reports given by the assembler?**<br/>
The QUAST report gives the vital metrics for calculating the contiguity, size, and quality of the assembly. In particular, the metrics provided are the total number of contigs (10), the total assembly length (3,115,034 bp), the size of the largest contig (2,762,475 bp), GC content (37.80%), and N50 (2,762,475 bp). This information allows to ascertain the level of fragmentation or contiguity of the assembly.

**8. What intermediate steps generate informative output about the assembly?**<br/>
Creation of these graphs of assemblies (in formats like .`fastg` for SPAdes or `.gfa` for Flye) is an extremely informative stage before the final set of contigs is obtained. While the assembler constructs the final set of contigs, it first constructs these graphs, indicating the connectivity between the sequences. Visualization of the intermediary graphs (by programs like Bandage) provides insight into the biological complexities of the sequence, including repetitive regions, such as insertion sequences, which make the graph messy, as well as circularized mobile elements like plasmids.

**9. How many contigs do you expect? How many do you obtain?**<br/>
Accordingly, a good quality assembly of a bacterial genome should comprise a single long primary contig for the circular chromosome and several smaller independent contigs for the plasmids.

In this case, the obtained result is completely consistent with this expectation, since I have received 10 contigs overall. What is more remarkable, the assembly is absolutely contiguous, since there was a single longest contig of 2,762,475 bp (which is the whole expected primary chromosome), while the rest of 9 contigs are apparently plasmidic.

**10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see?**<br/>
No, different assemblers would not yield identical outcomes with the very same data. Each assembler employs a distinct algorithm (such as the Overlap-Layout-Consensus or De Bruijn graph approach) and different levels of stringency in regard to error correction and repeat resolution.

For instance, the aforementioned PacBio assembly demonstrated the remarkable N50 of 2.76 Mb obtained in only 10 contigs. Should the analysis have been done with a short-read assembler (SPAdes or SOAPdenovo without PacBio data), the output would look entirely differently, yielding many more pieces of DNA. The reason is that a short-read assembler cannot jump the gaps within the repeat region (i.e., insertion sequences around the _vanHAX_ transposon), while a long-read assembler does not have this problem.

**11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?**<br/>
K-mers are defined as strings of length _k_ derived from the sequence reads. Assemblers such as SPAdes employ them to create De Bruijn graphs.

* **Small K-mers:** 
  * _Benefit:_ They are highly sensitive and can join together those parts of the genome that have been poorly covered by sequencing.
  * _Problem:_ They tend to collapse repetitive areas easily (where repeats exceed _k_ in length) since they will form a highly branched graph that will break into many small contigs.

* **Large K-mers:** 
  * _Benefit:_ They make a superb job in joining long repetitive areas and, therefore, produce a much more contiguous graph.
  * _Problem:_ They need to be accompanied by very high and uniform coverage of the genome by sequencing data.

**12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**<br/>
The read-correction stage compares the raw reads to one another to detect and fix systematic sequencing errors prior to constructing the graph. For instance, long-read sequences from PacBio and Nanopore technologies contain a large number of indels (random insertions and deletions). This ensures that no erroneous bubble nodes arise during construction of the graph, which otherwise would create more fragments of the genome assembly.

### Assembly Evaluation
**13. How does your assembly compare with the reference assembly? What could have caused the differences?**<br/>
As per the MUMmerplot (`e745_plot.png`), the assembly is very contigous, showing high synteny with the reference genome, as evident from the main diagonal. However, any break, gap, or anti-diagonal in the graph denotes a structural difference between the two genomes. It is quite natural to see such differences due to structural variants, as well as strain-specific horizontal gene transfers between different strains. In the current case, since _E. faecium_ E745 is a clinical isolate, it has gained its own unique mobile genetic elements, like transposons, phages, and the vancomycin-resistant _vanHAX_ plasmid, which do not exist in the reference genome at all.

**14. Do you think your assembly is better/worse than the public one?**<br/>
This _de novo_ assembly is very high-quality and competes well with if not beats, a typical public reference sequence for the strain in question. Indeed, this is evident from the QUAST output, where the massive contiguity is revealed through N50 values, where the whole chromosome seems to be reconstructed in one massive contig (N50 = 2,762,475 bp) out of 10 contigs in total. In addition, functional completeness is very impressive, where the BUSCO analysis on the lineage `lactobacillales_odb10` showed a 98.5% (396/402) of complete BUSCOs, where 97.5% are single-copy, while only 0.2% were missing. However, the most important thing is that this assembly uniquely includes the genome composition and resistance plasmid of the E745 clinical strain, and therefore will be more appropriate for downstream transcriptomic and Tn-Seq studies.

### Annotation
**15. What types of features are detected by the software? Would you trust the prediction of some features over others and why?**<br/>
Prokka identifies multiple kinds of genome elements: Coding DNA sequences (CDS), tRNAs, rRNAs, and tmRNAs. Non-coding RNAs, such as tRNAs and rRNAs, can be identified with great certainty compared to CDS by Prokka. The reason behind this belief is that non-coding RNAs have structural and sequence conservation in bacteria, which makes their identification relatively straightforward with tools such as `Aragorn` and `RNAmmer`/`Barrnap`. On the other hand, CDS depend on homology with databases, which means mutated or novel proteins may not be predicted, whereas nonfunctional pseudogenes may be predicted to be functional.

**16. How can you evaluate the quality of the obtained functional annotation?**<br/>
The accuracy of functional annotation could be assessed via checking the predicted proteins against the database of deep orthologues. This can be done using such tools as EggNOG-mapper or InterProScan to check whether the predicted proteins have reliable structural motifs and belong to Clusters of Orthologous Groups (COGs) or metabolic KEGG pathways. Also, the BUSCO analysis, which is performed for assembly assessment, demonstrates that the correct core conserved single-copy genes were annotated in a respective bacterial group.

**17. How many features of each kind are detected in your contigs? Do you detect the same number as the authors?**<br/>
There were altogether 3,093 Coding DNA Sequences (CDS), 70 tRNAs, and 1 tmRNA in these 10 contigs. The number is almost perfectly matched with the already known characteristics of _E. faecium_, which normally carries about 3,000 proteins. From the comparison with those provided by the original authors, I can easily see that there are virtually no differences between them, indicating that the hybrid genome structure has been annotated accurately.

**18. How many genes are annotated as 'hypothetical protein'? Why is that so? How would you tackle that problem?**<br/>
Among the 3,093 total CDS predicted, 1,361 are classified as “hypothetical protein”. This means that the gene prediction software, in this case Prodigal, manages to recognize the right Open Reading Frame (ORF) and both start and stop codons, but the resulting protein sequence does not show significant similarity to any known protein in the database.

The solution here would be a more in-depth annotation process, going beyond simple BLAST alignments and running the unknown sequence in programs such as EggNOG-mapper to obtain a COG (Clusters of Orthologous Groups) prediction, or InterProScan for protein domain predictions.

### Mapping
**19. What percentage of your reads map back to your contigs? Why do you think that is?**<br/>
Among all the Illumina reads used for mapping, 96.12% of them mapped back to the contigs generated using PacBio reads, and 94.50% were correctly paired. The extremely high percentage in the alignment represents one of the best results I can obtain as an independent cross-platform verification of the assembly. By aligning the highly accurate Illumina short reads to the assembly assembled using PacBio long reads, I know two facts: First, both the sequencing platforms have accurately sequenced the exact same DNA of the isolate E745, and secondly, the backbone of PacBio assembly has an extremely high accuracy at the base-pair level, having minimal errors or regions which could not have been assembled by Illumina reads.

**20. What do you interpret from your read coverage differences across the genome?**<br/>
The differences in the level of read coverage throughout the genome directly indicate the presence of copy number variants and extrachromosomal DNA sequences. According to the mapping statistics, the huge main chromosomal contig (`tig00000001`) forms the standard sequence coverage for one copy element, which equals about 80x coverage.

On the contrary, there are several contigs with an extremely high level of sequencing coverage. Specifically, contig `tig00000005` has an average of 263x coverage, while contig `tig00000008` has 225x coverage. Due to the fact that these sequencing levels are three times higher than the standard chromosomal coverage, it is a strong evidence of the fact that these contigs represent multiple copies of plasmids existing outside the chromosome in bacteria. This difference in replication rates perfectly demonstrates the structure of the genome of this strain, where acquired plasmids (possibly harboring AMR or virulence genes such as __vanHAX__ cluster) are produced in larger amounts than the chromosome.

**21. Do you see big differences between replicates?**<br/>
No, there are no significant discrepancies between the biological replicates. The mapping efficiencies of the tested RNA-Seq samples (ERR1797969 to ERR1797974) are strikingly similar, falling within an extremely narrow range from 98.20% to 98.56%. Additionally, the percentage of successfully paired sequences is strikingly stable in all the samples, being within the range of 96.00% to 96.72%. Such a high degree of similarity demonstrates that there were no significant biases, batch effects, or drops when isolating and preparing libraries from the RNA. It is a wonderful indicator of quality control, since it is based on a strong statistical background for further differential expression analysis.

### Read Counting
**22. What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**<br/>
As observed in the histogram generated, the distribution of average read counts per gene is quite right-skewed (following a Negative Binomial or Poisson distribution). This shows that most genes have relatively few mapped reads, while only a very tiny fraction of genes show extremely high read counts.

The answer is yes – most genes are indeed expressed. Taking an average for the whole experiment, it can be seen that most genes in the whole genome have at least one mapped read. But the presence of at least one mapped read does not indicate biological activity because there might be noise in the sequencing data. To confirm whether a gene is really active or not, an average of at least 10 raw counts is considered a standard threshold for a given gene.

![alt](https://github.com/Elcornevic/FaeSeq-E745/blob/main/analyses/05_rnaseq/counts/Average%20Read%20Count%20Distribution%20per%20Gene%20(Full%20Experiment).png)

### Expression Analyses
**23. If your expression results differ from those in the published article, why could it be?**<br/>
Although most of the results generated by expression analysis correlate well with the biological findings from the published paper (Zhang et al., 2017), there are some noticeable differences in the magnitude of the fold changes due to the application of various bioinformatics algorithms. While the original paper, using Rockhopper algorithm, pointed to the high upregulation of both purine (_purD_, _purH_) and pyrimidine (_pyrF_, _pyrK_2_) biosynthesis genes, my results, using DESeq2 approach, revealed an enormous upregulation (~300x) for the former (log2FC ~8.3) but only relatively small for the latter (log2FC 1.75 for _pyrK_2_ and 0.9 for _pyrF_). It is not surprising though, because DESeq2 uses empirical Bayes shrinkage estimation that tends to reduce the log2 fold changes of high variance genes compared to previous methods. Moreover, updates in genome annotation may have impacted the read mapping to different genes.

**24. How do the different samples and replicates cluster together?**<br/>
The PCA plot shows extremely tight clustering of the biological replicates within each of the groups under consideration. In fact, there is absolutely no overlap between the groups – the first principal component (PC1), measured along the X axis, accounts for a whopping 100% of the variance, resulting in a perfect separation between the BHI and Serum samples. At the same time, the second principal component (PC2), represented by the Y axis, accounts for 0% of the variance, thus signifying the absence of any sort of noise in terms of technical differences between the replicates. This is the ideal case in point for RNA-Seq data analysis; it proves without a doubt that the factor responsible for the observed transcriptional changes in the _E. faecium_ genome was its introduction into the human body.

**25. How did you sort your differential expression results? Why?**<br/>
In particular, the sorting of differential expression was done using the adjusted p-values (`padj`), which was done in ascending order while the log2 fold change was in descending order. Sorting on the basis of `padj` was an extremely important process since it involved very stringent correction for multiple testing via the Benjamini-Hochberg test that controls the False Discovery Rate (FDR). As a consequence of this sorting, I could be sure that the list consisted only of statistically meaningful genes and not due to any noise. After I had confirmed that, looking at the `log2foldchange` helped me to understand the degree of impact. For example, I could clearly see that the high level of expression spikes in case of the purine biosynthesis pathway (_purD_, _purH_) as compared to a low level of increase in others such as _pyrK_2_.

**26. Do you need a normalization step? What would you normalize against? Does DESeq do it?**<br/>
Yes, normalization step is essential for making the comparisons between RNA-Seq counts. As the number of sequences obtained in each run varies and RNA composition is highly divergent between the BHI and Serum samples, the counts cannot be compared. Normalization needs to be carried out using the sequencing depth of each sample.

This is done automatically in DESeq2 software by a "median-of-ratios" method. This procedure gives an accurate estimation of size factors. The reason why it is highly effective in normalizing RNA-Seq data is its ability to consider both sequencing depth and RNA composition to prevent bias due to the expression of some very abundant transcripts.

**27. What would you do to increase the statistical power of your expression analysis?**<br/>
The best way is to have a higher number of biological replicates for each condition. The current experimental design has only three biological replicates for both the BHI and Serum conditions. If I use five, or even more replicates, it will immensely help to have a better grasp of the biological variance in the _Enterococcus faecium_ species. Having more biological replicates reduces randomness in the data set and makes the software more capable of recognizing true differential expression of genes.

Statistically, the power can be greatly enhanced by conducting an independent filter prior to running the tests. The DESeq2 analysis package conducts this process automatically by eliminating genes that have extremely low or no read counts for all samples in the experiment before running the tests and adjusting the p-values. The elimination of these non-informative and non-expressed genes helps to eliminate the number of tests we conduct and therefore reduces the impact of the multiple testing correction process, making the test more sensitive statistically.

***

## Part II: Grade 5 Specific Questions (Paper 1)

### 1. Genome Assembly with Nanopore and Illumina reads
**1. Which assembly is more suitable for downstream analyses? Why?**<br/>
The hybrid assembly (produced using SPAdes on both Illumina and Nanopore reads) would be the most appropriate for subsequent use in analyses. The Nanopore method produces very long reads which can cross through difficult genomic regions that are highly repetitious, thus allowing the production of a very contiguous assembly. But the Nanopore method is prone to more errors such as deletions and insertions in sequences of homopolymers. On the other hand, the Illumina method produces very short but very high-quality base-level reads. Combining both methods in a hybrid assembly produces contiguity from long reads while the short reads produce the accuracy.

**2. What is the size of the largest contig of each assembly?**<br/>
* **Flye (Nanopore-only):** 393,349 bp (`contig_2`).
* **SPAdes (Hybrid):** 840,748 bp (`NODE_1`).

**3. Which assembly do you think is more accurate?**<br/>
The hybrid assembly created using SPAdes has a much higher accuracy at the nucleotide level. Although, the Nanopore-only assembly may be slightly better in terms of the chromosomal structure (produces chromosomes in fewer pieces), the sequencing process generates many mistakes in the reads. This problem is avoided in hybrid assemblies, as they are based on the use of corrected Illumina reads. Thus, the base-pair accuracy becomes immensely high, which is vital for future annotations and mutations.

**4. Compare total assembly length to known/expected genome size.**<br/>
Based on the literature on the _Enterococcus faecium_ E745 strain, it should have one chromosome of 2,765,010 base pairs and six plasmids of 9.3 Kbp – 223.7 kbp. All together, it is supposed that the total length of the genome would be around 3.0 Megabase pairs (Mb). According to the log file created by SPAdes, the output genome assembly had a size of 2,935,017 bp (around 2.93 Mb). Hence, the output genome assembly length fits perfectly well into the biological data.

### 6. Evaluating Antibiotic Resistance Potential
**1. How many antibiotics is the strain predicted to be resistant to? And sensitive?**<br/>
The strain is expected to be resistant to 12 particular antibiotics and susceptible to many other types.

* **Resistant Antibiotics (12):**

  * **Aminoglycosides:** Tobramycin, Dibekacin, Gentamicin, Sisomicin, and Netilmicin (conferring due to the presence of the _aac(6')-Ii_ gene).

  * **MLS (Macrolide, Lincosamide, Streptogramin B):** Erythromycin, Telithromycin, Quinupristin, Pristinamycin IA, and Virginiamycin S (conferring due to the _msr(C)_ gene).

  * **Glycopeptides:** Vancomycin and Teicoplanin (conferring due to the _VanHAX_ gene cluster).

  * In addition, the strain is also resistant to Nalidixic Acid, Ciprofloxacin (owing to point mutations in the _gyrA_ and _parC_ genes), and Ampicillin (owing to point mutations in the _pbp5_ gene).

* **Sensitive Antibiotics:**
It is expected that the strain will exhibit sensitivity to all other antibiotic classes for which results of "no hit found" and "no resistance" were observed, including Colistin, Fosfomycin, Fusidic Acid, Nitroimidazole, Oxazolidinone, Phenicol, Rifampicin, Sulphonamide, Tetracycline, Trimethoprim, and all tested Disinfectants.

**2. Which mutation in gyrA confers resistance to nalidixic acid and ciprofloxacin? And in parC?**<br/>
* In **_gyrA_:** The mutation has been identified as p.E87G (GAG → GGG nucleotide change leading to an amino acid substitution from Glutamic acid to Glycine).

* In **_parC_:** The mutation has been identified as p.S80I (AGC → ATC nucleotide change leading to an amino acid substitution from Serine to Isoleucine).

**3. Which mapping method uses ResFinder?**<br/>
ResFinder utilizes BLAST (Basic Local Alignment Search Tool) as its mapping method to identify acquired antimicrobial resistance genes by comparing assembled contigs against a curated database.

**4. Why is it important to evaluate the antibiotic resistance potential?**<br/>
The assessment of antibiotic resistance capability is very important for both clinical and public health reasons. For clinical reasons, it makes it possible to predict in real time whether a bacterium is susceptible to a particular antibiotic, thus making it possible to prescribe targeted treatment that would otherwise take a lot more time using conventional bacterial culturing techniques. Public health reasons include the need to conduct constant surveillance on multidrug resistance lineages. Identification of particular resistance determinants such as _VanHAX_ for glycopeptide resistance or _pbp5_ for ampicillin makes it possible to track the spread of the bacteria.

### 7. Identify Essential Genes for Growth in Human Serum (Tn-Seq)
**1. How did the authors get the data? What type of data is it?**<br/>
A transposon mutant library using mariner transposon was constructed for _E. faecium_ E745. The information was derived by conducting Tn-seq on the junctions where the transposon was inserted into the genome. In other words, the data was presented as count data with counts indicating the fitness of mutants at certain conditions based on the abundance of transposon insertions in 25-nucleotide windows of the genome.

**2. What is the goal of the Tn-Seq analysis?**<br/>
The major objective is to determine conditionally essential genes. By analyzing the relative abundance of the mutants before and after incubation in a nutritionally rich BHI broth culture and then in human serum, scientists can deduce the genes that are necessary for growth and proliferation under the difficult conditions of human blood. If a mutant library becomes depleted in insertions within a certain gene when cultured in serum, that gene is considered conditionally essential.

**3. Which genes seem to be important for _E. faecium_ to grow in human serum?**<br/>
I identified genes that are statistically essential for survival in human serum. These genes exhibited significant depletion in the serum mutant pool compared to the BHI control (Benjamini-Hochberg corrected P-value < 0.05).

| Gene ID | Gene Name | Product / Predicted Function |
| :--- | :--- | :--- |
| IBPFAHIO_02489 | *rpoN1* | RNA polymerase sigma-54 factor 1 |
| IBPFAHIO_00567 | *ftsW_2* | Putative peptidoglycan glycosyltransferase |
| IBPFAHIO_02102 | *manX_3* | PTS system mannose-specific EIIAB |
| IBPFAHIO_00152 | *mccF* | Microcin C7 self-immunity protein |

*Note: These candidates demonstrate a clear fitness defect (near-zero read counts) in serum replicates, confirming their role in metabolic adaptation to the host bloodstream environment.*