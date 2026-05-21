# Pipeline Execution, Results & Discussion

## 1. Reads Quality Control & Preprocessing
To ensure downstream accuracy, raw sequence data was evaluated and processed.
* **Methods:** Initial read quality was assessed using `FastQC`. Adapters and low-quality base calls (which can introduce artificial SNPs or break assemblies) were removed using `Trimmomatic`. 
* **Results:** [Insert brief note on how many reads survived, e.g., "Over X% of reads survived trimming, yielding high-quality data for assembly"].

## 2. Genome Assembly: Long-Read vs. Hybrid Approaches
A core objective was to reconstruct the *E. faecium* E745 genome to contextualize its antimicrobial resistance. 
* **Methods:** A primary assembly was performed using PacBio reads (`Canu`). To rigorously evaluate assembly strategies, independent assemblies were run using Nanopore reads alone (`Flye`) and a hybrid approach combining Illumina short reads with Nanopore long reads (`SPAdes`).
* **Results & Interpretation:** * **Nanopore-Only Limit:** The `Flye` assembly resulted in a highly fragmented chromosome (>80 contigs). This was biologically expected due to the low sequencing depth (~10x coverage), which starves the De Bruijn graph. However, the long reads successfully circularized a ~50kb mobile element (`contig_84`).
  * **Hybrid Superiority:** The hybrid `SPAdes` assembly successfully bridged the gap. By utilizing Illumina for base-level accuracy and Nanopore for scaffolding, the ~2.73 Mb *E. faecium* chromosome was resolved into just three main contiguous nodes.

## 3. Plasmid Identification & Structural Visualization
* **Methods:** The hybrid assembly graph (`assembly_graph.fastg`) was visualized using `Bandage`. `PlasmidFinder` and `ResFinder` were utilized to locate mobile resistance elements.
* **Results & Interpretation:** Bandage visualization revealed a complex chromosomal "hairball" core—indicative of repetitive insertion sequences (like IS1216) typical in *Enterococcus*—surrounded by isolated, high-coverage circular plasmids (e.g., NODE_5, NODE_6 with >80x coverage). BLAST analysis confirmed that the *vanHAX* operon (mediating vancomycin resistance) is localized within these mobile elements.

## 4. Genome Annotation (Structural & Functional)
* **Methods:** Genes were predicted using `Prokka`. To understand the biological roles of these proteins, `EggNOG-mapper` was used to assign Clusters of Orthologous Groups (COG) categories.
* **Results & Interpretation:** The genome is heavily enriched in specific functional categories essential for survival. For instance, [Insert number] genes were mapped to cell wall/membrane biogenesis (Category M), including essential targets like *pbp5* and *murA*.

## 5. Antimicrobial Resistance (AMR) & SNP Calling
* **Methods:** Short reads were mapped to the reference genome using `BWA`. `BCFtools` was utilized to call variants, which were visually confirmed using `IGV`.
* **Results:** The strain exhibits a robust AMR profile. Specific chromosomal mutations were identified, such as amino acid substitutions in *gyrA* and *parC*, which structurally explain the observed resistance to fluoroquinolones. Acquired resistance genes like *aac(6')-Ii* and *msr(C)* were also pinpointed to exact genomic coordinates.

## 6. Transcriptomics (RNA-Seq) & Essential Genes (Tn-Seq)
* **Methods:** RNA reads from BHI (rich medium) and human serum conditions were mapped with `BWA` and counted with `HTSeq`. Differential expression was calculated using `DESeq2` in R. Transposon-insertion sequencing (Tn-Seq) data was processed using `featureCounts` to find genes strictly required for serum growth.
* **Interpretation:** [Insert 2-3 sentences on your DESeq2 findings, e.g., "The differential expression analysis revealed significant upregulation in metabolic pathways when E. faecium is exposed to human serum, highlighting its opportunistic adaptation strategies."]

## 7. Daily Log
* **[Date]:** Evaluated data layout. Ran FastQC and Trimmomatic.
* **[Date]:** Executed Canu, Flye, and SPAdes assemblies. Compared N50 and contiguity.
* **[Date]:** Visualized hybrid assembly in Bandage. Confirmed VanHAX plasmid location.
* **[Date]:** Performed Prokka annotation and refined functional groups via EggNOG.
* **[Date]:** Investigated SNPs using IGV to confirm AMR mutations in gyrA/parC.
* **[Date]:** Executed DESeq2 pipeline for differential expression in serum vs. BHI.