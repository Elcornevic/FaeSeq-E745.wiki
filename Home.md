# Project Plan: Fitness Determinants of *E. faecium* E745

Welcome to the **FaeSeq-E745 wiki**! 

This site constitutes my Genome Analysis project lab notebook and final report at Uppsala University. On these pages, I describe the entire computational journey involved in exploring the genetic basis underlying how the opportunistic hospital infection-causing bacterium *Enterococcus faecium* manages to adapt and survive within human blood. In these pages, you will be able to see my project plan, computational pipeline from assembly to differentially expressed genes, and interpretation of results. If your purpose is either to review the code, methods, and/or results of this project, feel free to explore!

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
* **Genomic DNA:** PacBio long reads (for primary assembly) and Illumina short reads (for assembly polishing/correction).

* **Transcriptomic RNA:** Illumina short reads (RNA-seq).

Raw data is stored on UPPMAX at `/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/`.

## 5. Analyses and Software Pipeline
```mermaid
graph TD
    %% Define Data Inputs
    DNA_Long[(Raw PacBio DNA)] --> Assembly
    DNA_Short[(Raw Illumina DNA)] --> QC_DNA
    RNA_Short[(Raw Illumina RNA)] --> QC_RNA

    %% Pre-processing & QC
    QC_DNA[QC & Trimming<br/>FastQC, Trimmomatic] --> Polish
    QC_RNA[QC & Trimming<br/>FastQC, Trimmomatic] --> Map_RNA

    %% Assembly & Annotation
    Assembly[Genome Assembly<br/>Canu] --> Polish[Assembly Polishing<br/>BWA, SAMtools]
    Polish --> Eval[Assembly Evaluation<br/>QUAST, BUSCO, MUMmerplot]
    Eval --> Annotate[Genome Annotation<br/>Prokka]

    %% Transcriptomics
    Eval --> Map_RNA[RNA Read Mapping<br/>BWA]
    Map_RNA --> Count[Read Counting<br/>HTSeq]
    Annotate --> Count
    Count --> DE[Differential Expression<br/>DESeq2]

    %% Styling 
    classDef input fill:#f9f2f4,stroke:#c7254e,stroke-width:2px;
    classDef process fill:#e2f0d9,stroke:#548235,stroke-width:2px;
    classDef final fill:#deebf7,stroke:#2e75b6,stroke-width:2px;
    
    class DNA_Long,DNA_Short,RNA_Short input;
    class QC_DNA,QC_RNA,Assembly,Polish,Eval,Annotate,Map_RNA,Count process;
    class DE final;
```

## 6. Time Frame & Checkpoints

| Date | Analysis / Task | Status / Note |
| :--- | :--- | :--- |
| **March 27** | Compulsory Seminar | *Completed*  |
| **April 08** | Compulsory GitHub/Biology | *Completed*  |
| **April 10** | Project plan | *Completed*  |
| **April 15** | Genome assembly | *Completed* |
| **April 16** | **Compulsory Genome assembly** | **Checkpoint**  |
| **April 21** | Assembly evaluation |  |
| **April 28** | **Compulsory Annotation** | **Checkpoint**  |
| **May 05** | Comparative genomics |  |
| **May 08** | RNA trimming |  |
| **May 11** | **Compulsory RNA mapping** | **Checkpoint**  |
| **May 13** | Read counting |  |
| **May 19** | **Compulsory DE analysis** | **Checkpoint**  |
| **May 22** | Final GitHub Wiki | **Deadline**  |
| **May 26** | **Project presentations** | **Final**  |

## 7. Plan for Long Running Times
* **Genome Assembly (`Canu`):** Estimated ~2.5 hours.

* **Read Counting (`HTSeq`):** Estimated 2–7 hours.

These analyses will not be run interactively. Instead, they will be submitted to the UPPMAX queue as batch jobs using `sbatch` scripts (reserving a maximum of 2 cores via `#SBATCH -c 2`). Scripts will be written and submitted at the end of a lab session to run overnight, ensuring the output is ready for the next working day.

## 8. Data Management Plan
* **Raw Data:** Will never be duplicated or edited. Creation of symbolic links (`ln -s`) will be done from the local working directory that will refer to the actual raw data files stored on the course project directory.

* **File Compressing:** Large files (FASTQ, SAM) will either be stored as compressed (`.gz`) or changed into binary (`.bam`) files through `SAMtools`.

* **Directory Architecture:** There will be logical organization in organizing the code and data separately. The management of modular code for the R programming language and python will be done in the code directory so that it can look like what professionals do when trying to identify genetic mutations or doing meta-analysis.

```
genome_analyses/
├── analyses/
│   ├── 01_qc_and_trimming/
│   ├── 02_assembly/
│   ├── 03_annotation/
│   └── 04_rna_mapping/
├── code/
│   ├── 01_fastqc.sh
│   ├── 02_canu_assembly.sh
│   └── 03_deseq2_analysis.R
└── data/
    ├── raw_data/ (symlinks to /proj/.../)
    └── processed_data/
```

* **Version Control:** Bash scripts, R coding, markdown file documentation, among others, will be regularly added and committed to this GitHub account (`git add`, `git commit -m`, `git push origin main`).