# Pipeline Execution, Results & Discussion

## Methodology
The overall approach for the _Enterococcus faecium_ E745 project involved the use of a pipeline that combined multi-omics analyses from genome assembly up to transcriptomics and fitness profiling. The first step within the pipeline consisted of pre-processing the sequences across all data types, which comprised the raw sequences derived from Illumina, Nanopore, PacBio, RNA-seq, and Tn-seq platforms. Quality checks were carried out systematically through FastQC, and trimming of adapters and low-quality regions was accomplished via Trimmomatic in order to generate high-quality sequences prior to downstream analyses.

The process of genome reconstruction employed two approaches. The long-read assembly started with the processing of PacBio DNA sequences with Canu, followed by evaluation of the generated assembly with QUAST, BUSCO, and MUMmerplot. Meanwhile, a second approach was employed, where the assembly of nanopore sequences was done with Flye and SPAdes, followed by visualization with Bandage for validation purposes. After completing genome assembly, both structural and functional annotation were performed with the help of Prokka software, while annotation improvement was done with the help of EggNOG-mapper.

The downstream integration analysis was categorized into three thematic modules: antimicrobial resistance (AMR) characterization, transcriptional profiling, and fitness testing. The analysis of AMR involved alignment of the Illumina reads trimmed to the reference genome through BWA, variant calling using BCFtools, and visualization in IGV. Resistance genes acquired were detected through ResFinder while plasmids were identified via PlasmidFinder. Syntenic analysis was done through BLAST and ACT to determine the location within the genome of the resistance elements mentioned.

In both cases, the transcriptomic and fitness modules had specific mapping and quantification procedures used in the pipeline. In the case of RNA-seq, BWA was used to map the sequence reads against the genome, while the gene level counts were determined through HTseq; the data obtained were then used as the input for R-based differential expression analysis using DESeq2. Simultaneously, the Tn-Seq pipeline saw the mapping of transposon insertion sequences against the genome using BWA, as well as the determination of essential genes in human serum through featureCounts.

## Results
The genomic assembly of _Enterococcus faecium_ E745 provided an accurate reference genome, thereby enabling thorough subsequent analysis. As a result of the application of the hybrid approach with SPAdes for the assembly, the obtained genome is of about 2.93 Mb in size, which is highly similar to the genome of ~3.0 Mb in size. Confirmation of its structure was carried out using Bandage software, according to which the obtained assembly had a well-defined chromosomal core along with several high-coverage circularized plasmids. The presence of the latter was additionally proved with PlasmidFinder, and the localization of the _vanHAX_ operon was found with ResFinder.

![alt](https://github.com/Elcornevic/FaeSeq-E745/blob/main/analyses/09_extra_assembly/spades_hybrid/Bandage_results/DeBruijnGraph_COMPLETE.png)
_**Figure 1.** Assembly graph of the hybrid SPAdes assembly showing the chromosomal core and circularized plasmids._

Functionality and comparative genomics showed a genome structure resulting from horizontal gene transfer and adaptation to a certain ecological niche. Using the Prokka annotation tool, a few genes related to the synthesis of the cell wall and membranes were detected, while EggNOG-mapper verified these findings, showing that these genes belonged to COG Category M. An AMR profile included both acquired and natural resistance genes present in the form of point mutations in the genome. Successful validation of resistance-associated SNPs, such as the _gyrA_ p.E87G and _parC_ p.S80I mutations, using BWA-MEM and IGV software, proves the MDR (Multidrug-Resistant) nature of this strain.



## Discussion