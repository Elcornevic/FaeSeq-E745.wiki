# Pipeline Execution, Results & Discussion

## Pipeline Execution 
The overall approach for the _Enterococcus faecium_ E745 project involved the use of a pipeline that combined multi-omics analyses from genome assembly up to transcriptomics and fitness profiling. The first step within the pipeline consisted of pre-processing the sequences across all data types, which comprised the raw sequences derived from Illumina, Nanopore, PacBio, RNA-seq, and Tn-seq platforms. Quality checks were carried out systematically through FastQC, and trimming of adapters and low-quality regions was accomplished via Trimmomatic in order to generate high-quality sequences prior to downstream analyses.

The process of genome reconstruction employed two approaches. The long-read assembly started with the processing of PacBio DNA sequences with Canu, followed by evaluation of the generated assembly with QUAST, BUSCO, and MUMmerplot. Meanwhile, a second approach was employed, where the assembly of nanopore sequences was done with Flye and SPAdes, followed by visualization with Bandage for validation purposes. After completing genome assembly, both structural and functional annotation were performed with the help of Prokka software, while annotation improvement was done with the help of EggNOG-mapper.

