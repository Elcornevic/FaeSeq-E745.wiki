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
```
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

## 6. Time Frame and Checkpoints

## 7. Plan for Long Running Times

## 8. Data Management Plan
