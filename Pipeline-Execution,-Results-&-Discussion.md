# Pipeline Execution, Results & Discussion

## Methodology

### Summary
The overall approach for the _Enterococcus faecium_ E745 project involved the use of a pipeline that combined multi-omics analyses from genome assembly up to transcriptomics and fitness profiling. The first step within the pipeline consisted of pre-processing the sequences across all data types, which comprised the raw sequences derived from Illumina, Nanopore, PacBio, RNA-seq, and Tn-seq platforms. Quality checks were carried out systematically through FastQC v0.12.1-Java-17, and trimming of adapters and low-quality regions was accomplished via Trimmomatic v0.39-Java-17 in order to generate high-quality sequences prior to downstream analyses.

The process of genome reconstruction employed two approaches. The long-read assembly started with the processing of PacBio DNA sequences with Canu v2.3-GCCcore-13.3.0-Java-17, followed by evaluation of the generated assembly with QUAST v5.3.0, BUSCO v6.0.0, and MUMmerplot v4.0.1. Meanwhile, a second approach was employed, where the assembly of nanopore sequences was done with Flye v2.9.6-GCC-13.3.0 and SPAdes v4.2.0-GCC-13.3.0, followed by visualization with Bandage v0.9.0 for validation purposes. After completing genome assembly, both structural and functional annotation were performed with the help of Prokka software, while annotation improvement was done with the help of EggNOG-mapper.

The downstream integration analysis was categorized into three thematic modules: antimicrobial resistance (AMR) characterization, transcriptional profiling, and fitness testing. The analysis of AMR involved alignment of the Illumina reads trimmed to the reference genome through BWA, variant calling using BCFtools, and visualization in IGV. Resistance genes acquired were detected through ResFinder while plasmids were identified via PlasmidFinder. Syntenic analysis was done through BLAST and ACT to determine the location within the genome of the resistance elements mentioned.

In both cases, the transcriptomic and fitness modules had specific mapping and quantification procedures used in the pipeline. In the case of RNA-seq, BWA was used to map the sequence reads against the genome, while the gene level counts were determined through HTseq; the data obtained were then used as the input for R-based differential expression analysis using DESeq2. Simultaneously, the Tn-Seq pipeline saw the mapping of transposon insertion sequences against the genome using BWA, as well as the determination of essential genes in human serum through featureCounts.

### 0. Quality Control (QC) & Pre-processing
#### Methods
The first analysis for the raw sequences was performed using FastQC v0.12.1-Java-17. In most cases, the dataset provided (Nanopore, RNAseq, and Tnseq), the data was already pre-processed by the tutors.<br/>
However, the raw data from Illumina was subjected to manual pre-processing using the following parameters in Trimmomatic v0.39-Java-17:<br/>
* `Mode`: PE (Paired-End)
* `SLIDINGWINDOW:4:15`: This scans the entire read by using a sliding window of size 4 bases; it cuts if the average quality is less than 15.
* `MINLEN:36`: It trims off sequences shorter than 36 bases after trimming.

#### Initial Data Quality (Raw Data)
The following table summarizes the baseline statistics for the raw sequences before any filtering. 

_**Table 0.1.** Phred Quality Score Distribution of Raw Forward and Reverse Reads Prior to Trimming._
| Metric | Forward (R1) | Reverse (R2) |
| :--- | :--- | :--- |
| **Total Sequences** | 1,666,667 | 1,666,667 |
| **Total Bases** | 150 Mbp | 150 Mbp |
| **GC Content** | 37% | 37% |
| **Sequence Length** | 90 bp | 90 bp |

![alt](https://github.com/Elcornevic/FaeSeq-E745/blob/main/analyses/01_preprocessing/illumina_qc/Per%20base%20sequence%20quality_before.png)
_**Figure 0.1.** Comparison of sequence quality for E745-1.L500_SZAXPI015146-56_1_clean.fq.qz (left) and E745-1.L500_SZAXPI015146-56_2_clean.fq.qz (right), showing high-quality distributions prior trimming._

#### Trimming Impact & Final Quality

The trimming process was highly efficient, resulting in the following statistics:
* **Input Read Pairs:** 1,666,667
* **Both Surviving (Paired):** 1,594,960 (95.70%)
* **Forward Only Surviving:** 70,562 (4.23%)
* **Reverse Only Surviving:** 444 (0.03%)
* **Dropped:** 701 (0.04%)
Below are the final statistics for the cleaned files.

_**Table 0.2.** Phred Quality Score Distribution of Raw Forward and Reverse Reads Post-Trimming._
| Metric | Forward (R1) Clean | Reverse (R2) Clean |
| :--- | :--- | :--- |
| **Total Sequences** | 1,594,960 | 1,594,960 |
| **Total Bases** | 142.9 Mbp | 137.5 Mbp |
| **GC Content** | 37% | 37% |
| **Sequence Length** | 36-90 bp | 36-90 bp |

![alt](https://github.com/Elcornevic/FaeSeq-E745/blob/main/analyses/01_preprocessing/illumina_trimmed/fastqc_results/Per%20base%20sequence%20quality_after.png)
_**Figure 0.2.** Comparison of sequence quality for e745_R1_paired.fq.gz (left) and e745_R2_paired.fq.gz (right), showing high-quality distributions after trimming._

#### Discussion
It was observed that the trim operation was successful with an average of 95.70% of the reads left after the trimming. It shows that the initial data was of high-quality and needed no further processing except for removing the low-quality base calls from the 3’ end. It was essential in order to avoid any false positive variants being called during downstream analyses of AMR. With the help of the sliding window approach, all the biological information from high-quality bases was retained.

### 1. Genome Assembly & Validation
#### Methodology
In order to assemble the _Enterococcus faecium_ E745 genome, I adopted the following two methods for optimal results in terms of coverage and contiguity:
* **Long-read Assembly:** The long reads from PacBio sequencing were assembled using the Canu v2.3-GCCcore-13.3.0-Java-17 assembler with a specified genome size of 2.8 Mb and 4 threads.  
* **Alternative Nanopore Assembly:** This step aimed at testing and examining different genomic structures through _de novo_ assembly using the Flye v2.9.6-GCC-13.3.0 assembler.  
* **Hybrid Assembly:** The final step involves assembling the genome using SPAdes v4.2.0-GCC-13.3.0, which includes the nanopore assembly as well as the trimmed Illumina reads.

#### Assembly Statistics
The assembly quality was systematically evaluated using QUAST v5.3.0, that summarizes the performance metrics for each assembly strategy.

_**Table 1.1.** Comparison of assembly metrics across the three applied strategies._
| Metric | Canu + QUAST (PacBio) | Flye (Nanopore) | SPAdes + QUAST (Hybrid) |
| :--- | :--- | :--- | :--- |
| **Total Length** | 3,115,034 bp | 3,863,252 bp | 3,135,413 bp |
| **# Contigs** | 10 | 83 | 18 |
| **N50** | 2,762,475 bp | 85,332 bp | 488,217 bp |
| **GC Content** | 37.80% | 41.44% | 37.66% |

#### Validation
The assembly quality was verified through BUSCO v6.0.0 by benchmarking against the _lactobacillales_odb10_ reference genome set. The results presented in the table below demonstrate that the hybrid assembly has a completeness percentage of 98.5%.

_**Table 1.2.** BUSCO completeness assessment of the Canu assembly._
| BUSCO Category | Count | Percentage |
| :--- | :--- | :--- |
| **Complete BUSCOs (C)** | 396 | 98.5% |
| *-- Single-copy (S)* | 392 | 97.5% |
| *-- Duplicated (D)* | 4 | 1.0% |
| **Fragmented (F)** | 5 | 1.2% |
| **Missing (M)** | 1 | 0.2% |
| **Total groups searched (n)** | 402 | 100% |

Structural integrity and synteny were confirmed through dot plot analysis generated by MUMmerplot v4.0.1 against the _Enterococcus faecium_ DO reference genome ([NC_017960.1](https://www.ncbi.nlm.nih.gov/nuccore/NC_017960.1)). Visual inspection of the assembly graph in Bandage v0.9.0 further confirmed the chromosomal structure and successfully circularized plasmids.

![alt](https://github.com/Elcornevic/FaeSeq-E745/blob/main/analyses/02_assembly/evaluation/e745_plot.png)
_**Figure 1.1.** MUMmer dot plot analysis showing high synteny between the E745 hybrid assembly and the _E. faecium_ DO reference genome (NC_017960.1)._

![alt](https://github.com/Elcornevic/FaeSeq-E745/blob/main/analyses/09_extra_assembly/spades_hybrid/Bandage_results/DeBruijnGraph_COMPLETE.png)
_**Figure 1.2.** Assembly graph visualization using Bandage, confirming successful circularization of genomic contigs._

#### Discussion
Assembly comparison showed that Canu assembly generated using PacBio sequencing had the best contiguity, with an N50 of 2.76 Mb and BUSCO completeness score of 98.5%. MUMmerplot results were conclusive about high synteny with the reference genome. SPAdes hybrid assembly offered a good balance between the two; however, Canu assembly performed well regarding the long-range genomic structures. GC content was consistent across all assemblies (approximately 37%-42%), thereby affirming their biological validity. Therefore, Canu assembly can be relied upon to identify chromosomes and plasmids in E745 strain.

### 2. Functional Annotation
### 3. Antimicrobial Resistance (AMR) Characterization
### 4. Transcriptional Profiling (RNA-Seq)
### 5. Fitness Testing (Tn-Seq)
### 6. Genomic Synteny

## Results
The genome assembly of _Enterococcus faecium_ E745 was successful in generating a high-quality genome assembly reference for downstream analyses. In employing the hybrid approach, the use of SPAdes generated a genome length of about 2.93 Mb, consistent with the predicted length of the bacterial genome. Validation of the genome structure through Bandage showed a clear chromosomal structure along with highly covered circular plasmids (Figure 1). Enrichment in functional classes was observed through EggNOG-mapper (Figure 2).

![alt](https://github.com/Elcornevic/FaeSeq-E745/blob/main/analyses/09_extra_assembly/spades_hybrid/Bandage_results/DeBruijnGraph_COMPLETE.png)
_**Figure 1.** Assembly graph of the hybrid SPAdes assembly showing the chromosomal core and circularized plasmids._

![alt](https://github.com/Elcornevic/FaeSeq-E745/blob/main/analyses/08_deep_annotation/eggnog/Functional%20Categorization%20plot.png)
_**Figure 2.** COG functional distribution chart illustrating the metabolic and structural genomic priorities of E745._

The AMR profile included acquired antibiotic resistance genes as well as chromosome point mutations. The SNP identified at position 6470 in the _gyrA_ gene (A→G transition) was confirmed using the IGV approach (Figure 3). Moreover, principal component analysis (PCA) was performed for the global variance in gene expression, and it clearly demonstrates differences in BHI and serum media (Figure 4).

![alt](https://github.com/Elcornevic/FaeSeq-E745/blob/main/analyses/04_mapping/IGV/gyrA_(NC_017022.1%3A6208-8679).png)
_**Figure 3.** IGV snapshot showing the specific alignment and SNP location for gyrA or parC._

![alt](https://github.com/Elcornevic/FaeSeq-E745/blob/main/analyses/05_rnaseq/E745_PCA.png)
_**Figure 4.** PCA plot illustrating the distinct clustering of transcriptomic profiles between the BHI and human serum growth conditions._

Functional relationship between the genome and host adaption could be drawn through the use of transcriptomics and fitness profiling. Differential gene expression is demonstrated by the use of volcano plot in which significant up-regulation genes in relation to host adaptation were observed (Figure 5). Finally, synteny comparisons performed using BLAST and ACT showed that host-essential serum growth genes are commonly present in areas of genome plasticity, suggesting that _E. faecium_ E745 groups host essential metabolism-related genes in proximity to mobile elements (Figure 6).

![alt](https://github.com/Elcornevic/FaeSeq-E745/blob/main/analyses/05_rnaseq/E745_Volcano_Clean.png)
_**Figure 5.** Volcano plot displaying significantly differentially expressed genes, with key host-adaptation candidates highlighted._

![alt](https://github.com/Elcornevic/FaeSeq-E745/blob/main/analyses/06_synteny/ACT_Synteny_E745_vs_AUS0004_COMPLETE.png)
_**Figure 6.** Synteny comparison plot showing the genomic context of resistance and virulence loci relative to flanking mobile elements.._

## General Discussion & Speculation
The combined genomic and transcriptomic profiling of _Enterococcus faecium_ E745 highlights the complete range of adaptations utilized by the organism to survive and develop antibiotic resistance inside the human bloodstream. The construction of an accurate reference genome allowed the identification of the exact locations of the genes responsible for antimicrobial resistance, and the confirmation that the _vanHAX_ glycopeptide resistance operon is located on the highly replicated mobile plasmid instead of the chromosome. This location implies a very high rate of horizontal gene transfer, which plays an important role in the spread of vancomycin-resistant _Enterococcus_ (VRE) strains.

Additionally, the discovery of an extremely reliable SNP at nucleotide 6470 in the _gyrA_ gene offers a structural basis for the observed fluoroquinolone resistance in this strain. The verification of these mutations through IGV aligner ensures that these mutations are not just virtual changes generated during the analysis, but actually present in the clinical isolates and thus making them resistant to the conventional treatment regimen.

The transcriptomic data obtained via the RNA-Seq approach is yet another testament to the opportunistic nature of _E. faecium_. The separation seen in the PCA Plot and differential expression seen on the Volcano Plot are indicative of an intricate and complex transcriptional strategy designed to counter the effect of nutritional immunity exerted by the host. By combining our Tn-Seq data regarding gene fitness within this process, I observe that there is a clear hierarchy between our two approaches; whereas RNA-Seq provides insight into what this organism expresses during its adaptive process, Tn-Seq provides the information about the absolute metabolic limitations. The presence of the key genes adjacent to the mobile elements, as indicated by the synteny results, implies that _E. faecium_ E745 has evolved to position the host-essential metabolic genes adjacent to genome plasticity tools.

In summary, it can be noted that the presented analysis confirms that _E. faecium_ E745 is an advanced pathogen characterized by both flexible genomes provided by mobile plasmids and resistance encoded genetically by SNPs at the chromosome level. The combination of these two types of resistance along with the detection of the essential pathways for survival of the bacterium in serum makes it possible to claim that currently used antibiotics are ineffective against _E. faecium_ strains and should be reconsidered. Furthermore, the ability to survive due to essential clusters of metabolic genes provides potential targets for development of new antimicrobial drugs. Further research should pay particular attention to regulatory mechanisms responsible for interactions between these two types of genes.