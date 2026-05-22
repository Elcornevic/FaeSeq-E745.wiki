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
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│                   ├── f
│               ├── 1-overlapper/
│               ├── 2-correction/
│               ├── e745.corStore/
│               ├── e745.loadCorrectedReads.log
│               ├── e745.ovlStore/
│               ├── e745.ovlStore.000001.out
│               ├── e745.ovlStore.config
│               ├── e745.ovlStore.config.txt
│               ├── e745.ovlStore.err
│               ├── e745.ovlStore.sh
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
│           ├── e745.seqStore.err
│           ├── e745.seqStore.sh
│           ├── e745.trimmedReads.fasta.gz
│           ├── e745.unassembled.fasta
│           ├── trimming/
│           └── unitigging/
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