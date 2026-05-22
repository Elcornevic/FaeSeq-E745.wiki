# Project Plan: Fitness Determinants of *E. faecium* E745

Welcome to the **FaeSeq-E745 wiki**! 

This site constitutes my Genome Analysis project lab notebook and final report at Uppsala University. On these pages, I describe the entire computational journey involved in exploring the genetic basis underlying how the opportunistic hospital infection-causing bacterium *Enterococcus faecium* manages to adapt and survive within human blood. In these pages, you will be able to see my project plan, computational pipeline from assembly to differentially expressed genes, and interpretation of results. If your purpose is either to review the code, methods, and/or results of this project, feel free to explore!
aw_data/ (symlinks to /proj/.../)
    └── processed_data/
## 1. Overview of the Project
In the present study, the aim is to replicate and extend the results obtained by Zhang *et al.* (2017). The current work will examine the molecular mechanisms that facilitate growth and adaptation of the vancomycin-resistant *Enterococcus faecium* E745, which is one of the most prevalent pathogens responsible for infections in the hospital setting. For this purpose, this research will be centered on genes that facilitate adaptation in nutrient-poor conditions like human serum.

## 2. Goals
* Assemble *de novo* the genome of *E. faecium* E745 and assess the quality of the assembly.

* Annotate the genome for structural and functional elements.

* Conduct a synteny analysis using a closely related reference genome.

* Perform an RNA-seq mapping and DE analysis to find genes that are overexpressed when grown in human serum relative to a rich culture medium (BHI).

* Find genes required for growth using Tn-Seq or a hybrid assembly (Illumina + Nanopore/PacBio).

## 3. Type of Sample
**Organism:** *Enterococcus faecium* strain E745 (a clade A-1 clinical isolate).

**Conditions:** Cultures grown during exponential phase in two environments:

* Rich medium (Brain Heart Infusion - BHI broth)

* Heat-inactivated human serum (mimicking the bloodstream environment).

## 4. Type of Data
* **Genomic DNA:** PacBio long reads (for primary assembly), Illumina short reads (for assembly polishing/correction), and Nanopore long reads (for alternative hybrid assembly comparison).

* **Transcriptomic RNA:** Illumina short reads (RNA-seq).

* **Tn-Seq Data:** Illumina short reads (for identifying essential serum-growth genes).

Raw data is stored on UPPMAX at `/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/`.

## 5. Analyses and Software Pipeline
```mermaid
graph TD
    %% Define Data Inputs (Basic)
    PacBio[(Raw PacBio DNA)] --> Asm_Basic
    RNA[(Raw RNA-Seq)] --> QC_RNA

    %% Define Data Inputs (Extra)
    Illumina_DNA[(Raw Illumina DNA)] --> QC_DNA
    Nanopore[(Raw Nanopore DNA)] --> Asm_Extra
    TnSeq[(Raw Tn-Seq)] --> QC_Tn

    %% --------------------------------
    %% PREPROCESSING
    %% --------------------------------
    QC_RNA[QC & Trimming<br/>FastQC, Trimmomatic] --> Map_RNA
    QC_DNA[QC & Trimming<br/>FastQC, Trimmomatic] --> Asm_Extra
    QC_DNA --> Map_DNA
    QC_Tn[QC & Trimming] --> Map_Tn

    %% --------------------------------
    %% ASSEMBLY & EVALUATION
    %% --------------------------------
    Asm_Basic[Genome Assembly<br/>Canu] --> Eval_Basic[Assembly Evaluation<br/>QUAST, BUSCO, MUMmerplot]
    Asm_Extra[Extra Assembly<br/>Flye, SPAdes] --> Eval_Extra[Extra Evaluation<br/>Bandage]
    
    Eval_Basic --> Annot_Basic[Genome Annotation<br/>Prokka]
    Eval_Basic --> Synteny[Synteny Comparison<br/>BLAST, ACT]
    Eval_Basic --> Plasmid[Plasmid Identification<br/>PlasmidFinder]

    %% --------------------------------
    %% ANNOTATION & DOWNSTREAM
    %% --------------------------------
    Annot_Basic --> Annot_Ref[Annotation Refinement<br/>EggNOG-mapper]
    Annot_Basic --> AMR[Evaluate Antibiotic Resistance<br/>ResFinder]
    
    %% --------------------------------
    %% SNP CALLING (Extra)
    %% --------------------------------
    Eval_Basic --> Map_DNA[Map Illumina to Assembly<br/>BWA]
    Map_DNA --> SNP[SNP Calling<br/>BCFtools, IGV]

    %% --------------------------------
    %% TRANSCRIPTOMICS (Basic)
    %% --------------------------------
    Eval_Basic --> Map_RNA[RNA Read Mapping<br/>BWA]
    Map_RNA --> Count_RNA[Read Counting<br/>HTSeq]
    Annot_Basic --> Count_RNA
    Count_RNA --> DE[Differential Expression<br/>DESeq2]

    %% --------------------------------
    %% TN-SEQ (Extra)
    %% --------------------------------
    Eval_Basic --> Map_Tn[Tn-Seq Read Mapping<br/>BWA]
    Map_Tn --> Essential[Identify Essential Genes in Serum<br/>featureCounts]

    %% --------------------------------
    %% STYLING
    %% --------------------------------
    classDef basic_input fill:#f9f2f4,stroke:#c7254e,stroke-width:2px;
    classDef extra_input fill:#fcf8e3,stroke:#8a6d3b,stroke-width:2px;
    classDef basic_proc fill:#e2f0d9,stroke:#548235,stroke-width:2px;
    classDef extra_proc fill:#d9edf7,stroke:#31708f,stroke-width:2px;
    classDef final fill:#e4d7f5,stroke:#673ab7,stroke-width:2px;

    class PacBio,RNA basic_input;
    class Illumina_DNA,Nanopore,TnSeq extra_input;
    class Asm_Basic,Eval_Basic,Annot_Basic,QC_RNA,Map_RNA,Count_RNA,Synteny basic_proc;
    class QC_DNA,Asm_Extra,Eval_Extra,QC_Tn,Map_Tn,Map_DNA,SNP,Plasmid,AMR,Annot_Ref,Essential extra_proc;
    class DE final;
```

## 6. Time Frame & Checkpoints

| Date | Analysis / Task | Status / Note |
| :--- | :--- | :--- |
| **March 27** | Compulsory Seminar | *Completed*  |
| **April 08** | Compulsory GitHub/Biology | *Completed*  |
| **April 10** | Project plan | *Completed*  |
| **April 15** | Genome assembly | *Completed* |
| **April 16** | **Compulsory Genome assembly** | **Checkpoint ✅**  |
| **April 21** | Assembly evaluation | *Completed* |
| **April 28** | **Compulsory Annotation** | **Checkpoint ✅**  |
| **May 05** | Comparative genomics | *Completed* |
| **May 08** | RNA trimming | *Completed* |
| **May 11** | **Compulsory RNA mapping** | **Checkpoint ✅**  |
| **May 13** | Read counting | *Completed* |
| **May 19** | **Compulsory DE analysis** | **Checkpoint ✅**  |
| **May 22** | Final GitHub Wiki | **Deadline**  |
| **May 26** | **Project presentations** | **Final**  |

## 7. Plan for Long Running Times
* **Genome Assembly (`Canu`):** Estimated ~2.5 hours.

* **Read Counting (`HTSeq`):** Estimated 2–7 hours.

* **Annotation Refinement (`eggNOGmapper`)**: Estimated ~13 hours.

These analyses will not be run interactively. Instead, they will be submitted to the UPPMAX queue as batch jobs using `sbatch` scripts (reserving a maximum of 2 cores via `#SBATCH -c 4`). Scripts will be written and submitted at the end of a lab session to run overnight, ensuring the output is ready for the next working day.

## 8. Data Management Plan
* **Raw Data:** Will never be duplicated or edited. Creation of symbolic links (`ln -s`) will be done from the local working directory that will refer to the actual raw data files stored on the course project directory.

* **File Compressing:** Large files (FASTQ, SAM) will either be stored as compressed (`.gz`) or changed into binary (`.bam`) files through `SAMtools`.

* **Directory Architecture:** There will be logical organization in organizing the code and data separately. The management of modular code for the R programming language and python will be done in the code directory so that it can look like what professionals do when trying to identify genetic mutations or doing meta-analysis.

```
genome_analyses/
├── analyses/
│   ├── 00_reference/
│       ├── e_faecium_Aus0004.fasta
│       ├── e_faecium_Aus0004.fasta.amb
│       ├── e_faecium_Aus0004.fasta.ann
│       ├── e_faecium_Aus0004.fasta.bwt
│       ├── e_faecium_Aus0004.fasta.fai
│       ├── e_faecium_Aus0004.fasta.pac
│       ├── e_faecium_Aus0004.fasta.sa
│       └── e_faecium_Aus0004.gff
│   ├── 01_preprocessing/
│       ├── illumina_qc/
│           └── raw/
│               ├── E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html
│               ├── E745-1.L500_SZAXPI015146-56_1_clean_fastqc.zip
│               ├── E745-1.L500_SZAXPI015146-56_2_clean_fastqc.html
│               ├── E745-1.L500_SZAXPI015146-56_2_clean_fastqc.zip
│       └── illumina_trimmed/
│           ├── e745_R1_paired.fq.gz
│           ├── e745_R1_unpaired.fq.gz
│           ├── e745_R2_paired.fq.gz
│           ├── e745_R2_unpaired.fq.gz
│           ├── e745_trim.5155063.out
│           ├── fastqc_results/
│               ├── e745_R1_paired_fastqc.html
│               ├── e745_R1_paired_fastqc.zip
│               ├── e745_R2_paired_fastqc.html
│               └── e745_R2_paired_fastqc.zip
│           └── run_trimmomatic.sh
│   ├── 02_assembly/
│       ├── e745_assembly/
│           ├── canu-logs/
│               ├── 1776411811_p65.uppmax.uu.se_105399_canu
│               └── 1776415086_p65.uppmax.uu.se_558713_canu
│           ├── canu-scripts/
│           ├── correction/
│               ├── 0-mercounts/
│                   ├── e745.ms16.config.01.out
│                   ├── e745.ms16.config.02.out
│                   ├── e745.ms16.config.04.out
│                   ├── e745.ms16.dump
│                   ├── e745.ms16.histogram
│                   ├── e745.ms16.histogram.gp
│                   ├── e745.ms16.histogram.png
│                   ├── e745.ms16.ignore.gz
│                   ├── meryl-configure.sh
│                   ├── meryl-count.000001.out
│                   ├── meryl-count.jobSubmit-01.out
│                   ├── meryl-count.jobSubmit-01.sh
│                   ├── meryl-count.sh
│                   ├── meryl-count.success
│                   ├── meryl-make-ignore.pl
│                   ├── meryl-process.000001.out
│                   ├── meryl-process.sh
│                   └── meryl-process.success
│               ├── 1-overlapper/
│                   ├── mhap.000001.out
│                   ├── mhap.000002.out
│                   ├── mhap.000003.out
│                   ├── mhap.000004.out
│                   ├── mhap.000005.out
│                   ├── mhap.000006.out
│                   ├── mhap.000007.out
│                   ├── mhap.000008.out
│                   ├── mhap.000009.out
│                   ├── mhap.000010.out
│                   ├── mhap.000011.out
│                   ├── mhap.000012.out
│                   ├── mhap.000013.out
│                   ├── mhap.files
│                   ├── mhap.sh
│                   ├── ovljob.files
│                   ├── ovljob.more.files
│                   ├── partitioning.log
│                   ├── precompute.000001.out
│                   ├── precompute.000002.out
│                   ├── precompute.000003.out
│                   ├── precompute.000004.out
│                   ├── precompute.000005.out
│                   ├── precompute.000006.out
│                   ├── precompute.000007.out
│                   ├── precompute.files
│                   ├── precompute.sh
│                   └── queries.tar
│               ├── 2-correction/
│                   ├── corjob.files
│                   ├── correctReadsPartition.batches
│                   ├── correctReadsPartition.sh
│                   ├── correctReads.sh
│                   ├── e745.readsToCorrect
│                   ├── e745.readsToCorrect.err
│                   ├── e745.readsToCorrect.log
│                   ├── e745.readsToCorrect.stats
│                   └── results/
│               ├── e745.corStore/
│                   ├── seqDB.v001.dat
│                   └── seqDB.v001.tig
│               ├── e745.loadCorrectedReads.log
│               ├── e745.ovlStore/
│                   ├── 0001-001
│                   ├── index
│                   ├── info
│                   └── statistics
│               ├── e745.ovlStore.000001.out
│               ├── e745.ovlStore.config
│               ├── e745.ovlStore.config.txt
│               ├── e745.ovlStore.err
│               └── e745.ovlStore.sh
│           ├── e745.contigs.bam
│           ├── e745.contigs.bam.csi
│           ├── e745.contigs.fasta
│           ├── e745.contigs.fasta.amb
│           ├── e745.contigs.fasta.ann
│           ├── e745.contigs.fasta.bwt
│           ├── e745.contigs.fasta.fai
│           ├── e745.contigs.fasta.pac
│           ├── e745.contigs.fasta.sa
│           ├── e745.contigs.layout.readToTig
│           ├── e745.contigs.layout.tigInfo
│           ├── e745.correctedReads.fasta.gz
│           ├── e745.seqStore/
│               ├── blobs.0001
│               ├── blobs.0003
│               ├── errorLog
│               ├── info
│               ├── info.txt
│               ├── libraries
│               ├── libraries.txt
│               ├── readlengths-cor.dat
│               ├── readlengths-cor.gp
│               ├── readlengths-cor.png
│               ├── readlengths-cor.txt
│               ├── readlengths-obt.dat
│               ├── readlengths-obt.gp
│               ├── readlengths-obt.png
│               ├── readlengths-obt.txt
│               ├── readlengths-utg.dat
│               ├── readlengths-utg.gp
│               ├── readlengths-utg.png
│               ├── readlengths-utg.txt
│               ├── readNames.txt
│               ├── reads
│               ├── reads-corc
│               ├── reads-coru
│               ├── reads-rawc
│               ├── reads-rawu
│               ├── version.001/
│                   ├── info
│                   ├── info.txt
│                   ├── libraries
│                   ├── reads
│                   ├── reads-corc
│                   ├── reads-coru
│                   ├── reads-rawc
│                   └── reads-rawu
│               ├── version.002/
│                   ├── info
│                   ├── info.txt
│                   ├── libraries
│                   ├── reads
│                   ├── reads-corc
│                   ├── reads-coru
│                   ├── reads-rawc
│                   └── reads-rawu
│               └── version.003/
│                   ├── info
│                   ├── info.txt
│                   ├── libraries
│                   ├── reads
│                   ├── reads-corc
│                   ├── reads-coru
│                   ├── reads-rawc
│                   └── reads-rawu
│           ├── e745.seqStore.err
│           ├── e745.seqStore.sh
│           ├── e745.trimmedReads.fasta.gz
│           ├── e745.unassembled.fasta
│           ├── trimming/
│               ├── 0-mercounts/
│                   ├── e745.ms22.config.01.out
│                   ├── e745.ms22.dump
│                   ├── e745.ms22.histogram
│                   ├── e745.ms22.histogram.gp
│                   ├── e745.ms22.histogram.png
│                   ├── e745.ms22.ignore.gz
│                   ├── meryl-configure.sh
│                   ├── meryl-count.000001.out
│                   ├── meryl-count.sh
│                   ├── meryl-count.success
│                   ├── meryl-make-ignore.pl
│                   ├── meryl-process.000001.out
│                   ├── meryl-process.sh
│                   └── meryl-process.success
│               ├── 1-overlapper/
│                   ├── e745.partition.err
│                   ├── e745.partition.ovlbat
│                   ├── e745.partition.ovljob
│                   ├── e745.partition.ovlopt
│                   ├── overlap.000001.out
│                   ├── overlap.000002.out
│                   ├── overlap.sh
│                   ├── ovljob.files
│                   └── ovljob.more.files
│               ├── 3-overlapbasedtrimming/
│                   ├── e745.1.trimReads.clear
│                   ├── e745.1.trimReads.inputDeletedReads.dat
│                   ├── e745.1.trimReads.inputDeletedReads.gp
│                   ├── e745.1.trimReads.inputDeletedReads.png
│                   ├── e745.1.trimReads.inputNoTrimReads.dat
│                   ├── e745.1.trimReads.inputNoTrimReads.gp
│                   ├── e745.1.trimReads.inputNoTrimReads.png
│                   ├── e745.1.trimReads.inputReads.dat
│                   ├── e745.1.trimReads.inputReads.gp
│                   ├── e745.1.trimReads.inputReads.png
│                   ├── e745.1.trimReads.log
│                   ├── e745.1.trimReads.outputDeletedReads.dat
│                   ├── e745.1.trimReads.outputDeletedReads.gp
│                   ├── e745.1.trimReads.outputDeletedReads.png
│                   ├── e745.1.trimReads.outputNoOvlReads.dat
│                   ├── e745.1.trimReads.outputNoOvlReads.gp
│                   ├── e745.1.trimReads.outputNoOvlReads.png
│                   ├── e745.1.trimReads.outputTrimmedReads.dat
│                   ├── e745.1.trimReads.outputTrimmedReads.gp
│                   ├── e745.1.trimReads.outputTrimmedReads.png
│                   ├── e745.1.trimReads.outputUnchangedReads.dat
│                   ├── e745.1.trimReads.outputUnchangedReads.gp
│                   ├── e745.1.trimReads.outputUnchangedReads.png
│                   ├── e745.1.trimReads.stats
│                   ├── e745.1.trimReads.trim3.dat
│                   ├── e745.1.trimReads.trim3.gp
│                   ├── e745.1.trimReads.trim3.png
│                   ├── e745.1.trimReads.trim5.dat
│                   ├── e745.1.trimReads.trim5.gp
│                   ├── e745.1.trimReads.trim5.png
│                   ├── e745.1.splitReads.clear
│                   ├── e745.1.splitReads.log
│                   └── e745.1.splitReads.stats
│               ├── e745.ovlStore/
│                   ├── 0001-001
│                   ├── index
│                   ├── info
│                   └── statistics
│               ├── e745.ovlStore.000001.out
│               ├── e745.ovlStore.config
│               ├── e745.ovlStore.config.txt
│               ├── e745.ovlStore.err
│               └── e745.ovlStore.sh
│           └── unitigging/
│               ├── 0-mercounts/
│                   ├── e745.ms22.config.01.out
│                   ├── e745.ms22.dump
│                   ├── e745.ms22.histogram
│                   ├── e745.ms22.histogram.gp
│                   ├── e745.ms22.histogram.png
│                   ├── e745.ms22.ignore.gz
│                   ├── meryl-configure.sh
│                   ├── meryl-count.000001.out
│                   ├── meryl-count.sh
│                   ├── meryl-count.success
│                   ├── meryl-make-ignore.pl
│                   ├── meryl-process.000001.out
│                   ├── meryl-process.sh
│                   └── meryl-process.success
│               ├── 1-overlapper/
│                   ├── e745.partition.err
│                   ├── e745.partition.ovlbat
│                   ├── e745.partition.ovljob
│                   ├── e745.partition.ovlopt
│                   ├── overlap.000001.out
│                   ├── overlap.000002.out
│                   ├── overlap.sh
│                   ├── ovljob.files
│                   └── ovljob.more.files
│               ├── 3-overlapErrorAdjustment/
│                   ├── 00001.oea
│                   ├── oea.000001.out
│                   ├── oea.apply.err
│                   ├── oea.files
│                   ├── oea.sh
│                   ├── red.000001.out
│                   ├── red.red
│                   └── red.sh
│               ├── 4-unitigger/
│                   ├── e745.003.buildGreedy.sizes
│                   ├── e745.003.buildGreedy.sizes
│                   ├── e745.003.buildGreedy.sizes
│                   ├── e745.003.buildGreedy.sizes
│                   ├── e745.003.buildGreedy.sizes
│                   ├── e745.003.buildGreedy.sizes
│                   └── unitigger.success
│               ├── 5-consensus/
│               ├── e745.ctgStore/
│               ├── e745.ovlStore/
│                   ├── 0001-001
│                   ├── index
│                   ├── info
│                   └── statistics
│               ├── e745.ovlStore.000001.out
│               ├── e745.ovlStore.config
│               ├── e745.ovlStore.config.txt
│               ├── e745.ovlStore.err
│               ├── e745.ovlStore.per-read.log
│               ├── e745.ovlStore.sh
│               └── e745.ovlStore.summary
│       ├── e745_canu.4930207.out
│       ├── evaluation/
│       └── run_canu.sh
│   ├── 03_annotation/
│   ├── 04_mapping/
│   ├── 05_rnaseq/
│   ├── 06_synteny/
│   ├── 07_tnseq/
│   ├── 08_deep_annotation/
│   ├── 09_extra_assembly/
│   └── 10_plasmid_identification/
├── code/
│   ├── 01_fastqc.sh
│   ├── 02_canu_assembly.sh
│   └── 03_deseq2_analysis.R
├── data/
│   ├── raw_data/ (symlinks to /proj/.../)
│   └── processed_data/
└── README.md
```

* **Version Control:** Bash scripts, R coding, markdown file documentation, among others, will be regularly added and committed to this GitHub account (`git add`, `git commit -m`, `git push origin main`).