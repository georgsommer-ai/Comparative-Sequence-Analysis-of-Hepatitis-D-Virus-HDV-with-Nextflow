## Comparative Sequence Analysis of Hepatitis D Virus (HDV) with Nextflow
<br>
Nextflow DSL2 · Automated Sequence Retrieval (NCBI Entrez) · Multiple Sequence Alignment (MAFFT) · Alignment Trimming (trimAl) · Apptainer · Reproducible Workflows
<br>
<br>


### 1. Project Overview

#### 1.1 Purpose of this Work:

At the core of this repository is the **comparative nucleotide sequence analysis of Hepatitis D Virus (HDV)** to investigate its genetic diversity and prepare sequence alignments for downstream evolutionary and phylogenetic analyses.

The project is based on a bioinformatics task proposed by **Prof. Dr.-Ing. Piotr Wojciech Dabrowski (HTW Berlin)**.

The **goal was to demonstrate my skills** in workflow development, computational sequence analysis, containerization, and reproducible research using **Nextflow** and **Apptainer**.

The objective was to automate previously manual sequence analysis steps and prepare the resulting alignment for downstream evolutionary and phylogenetic analyses.

https://www.ncbi.nlm.nih.gov/search/all/?term=M21012
<br>
<br>


#### 1.2 Biological Context:

**Hepatitis D Virus (HDV)** is a small, single-stranded, circular RNA virus with a genome of approximately 1,700 nucleotides. It depends on Hepatitis B Virus (HBV) for the production of infectious viral particles.

HDV exhibits substantial **genetic diversity**, with eight distinct genotypes (HDV-1 to HDV-8). Chronic HDV infection is associated with an increased risk of liver cirrhosis and hepatocellular carcinoma (HCC).

**Comparative nucleotide sequence analysis** provides the basis for identifying conserved and variable genomic regions and investigating evolutionary relationships between viral isolates.

https://pmc.ncbi.nlm.nih.gov/articles/PMC11124437/
<br>
<br>



#### 1.3 Research Questions

**a.** To what extent do the nucleotide sequences of different HDV isolates differ?

**b.** Which genomic regions are **evolutionarily conserved**, and which exhibit a high degree of **sequence variability**?

**c.** How does automated alignment trimming affect alignment length, gap content, and sequence retention?



#### 1.4 Bioinformatics Tasks

To address these research questions, a **reproducible, containerized workflow using Nextflow DSL2 and Apptainer** was implemented:

1. Retrieve the reference nucleotide sequence from NCBI GenBank.
2. Retrieve the comparative sequence dataset from GitLab.
3. Combine both datasets into a single FASTA file.
4. Perform **multiple sequence alignment** using MAFFT.
5. Perform **alignment trimming** using trimAl.

The resulting trimmed alignment serves as the basis for downstream evolutionary and phylogenetic analyses.




#### 1.5 Dataset

The analysis is based on two publicly available nucleotide sequence sources:

**Reference sequence:** Complete genome of Hepatitis D Virus genotype 1 (HDV-1), GenBank accession **M21012.1**.

https://www.ncbi.nlm.nih.gov/nuccore/M21012.1

**Comparative sequence dataset:** Hepatitis virus nucleotide sequences in FASTA format (`hepatitis_combined.fasta`).

https://gitlab.com/dabrowskiw/cq-examples/-/blob/master/data/hepatitis_combined.fasta
<br>
<br>



#### 1.6 Workflow Design Requirements

- **Software portability:** Execution of MAFFT and trimAl in version-pinned Apptainer containers without local installations of either tool.
- **Data caching:** Avoidance of redundant sequence downloads.
- **Parameterization:** Configurable reference accession without modifying the workflow code.
- **Modularity:** Independent, reusable Nextflow DSL2 processes.
<br>
<br>



### 2. Main Findings / Answers to the Research Questions


**a.** To what extent do the nucleotide sequences of different HDV isolates differ?

Pairwise nucleotide sequence identity ranges from **83.8% to 96.3%**.

- Sequence identity between the HDV reference (M21012.1) and the five comparative sequences ranges from **85.4% to 89.2%**.
- Sequences seq2, seq3, seq4, and seq5 exhibit particularly high pairwise sequence identity (94.8-96.3%).

**Conclusion a:** The sequences exhibit considerable genetic variability, with a subset of highly similar sequences.

**b.** Which genomic regions are **evolutionarily conserved**, and which exhibit a high degree of **sequence variability**?

Of the 1,611 alignment positions containing unambiguous nucleotides across all six sequences:

- **1,254 positions (77.8%)** are conserved.
- **357 positions (22.2%)** are variable.

Analysis of 100-nucleotide windows relative to the reference genome (M21012.1) identifies:

| Reference positions | Conserved positions |
|---|---:|
| 1-100 | 56.7% |
| 101-200 | 45.3% |
| 401-500 | 90.0% |
| 701-800 | 92.4% |
| 1101-1200 | 94.9% |

**Conclusion b:** Sequence conservation is unevenly distributed across the genome. Positions 1101-1200 exhibit the highest conservation, whereas positions 101-200 exhibit the highest variability among the evaluated windows. These findings indicate conservation within the analyzed dataset but do not establish evolutionary constraints.

**c.** How does automated alignment trimming affect alignment length, gap content, and sequence retention?

| Metric | Before trimming | After trimming |
|---|---:|---:|
| Number of sequences | 6 | 6 |
| Alignment length | 1,697 | 1,672 |
| Gap-containing columns | 32 | 7 |
| Total gaps | 111 | 7 |
| Gap content | 1.09% | 0.07% |

**Conclusion c:** Automated alignment trimming using trimAl removed **93.7% of all alignment gaps** while retaining **98.53% of the original alignment** and all six sequences.



### 2. Alte Version: Main Findings / Answers to the Research Questions

The Nextflow workflow successfully generated a multiple sequence alignment of **six nucleotide sequences**.

Alignment trimming reduced the alignment length from **1,697 to 1,672 positions**, retaining **98.53% of the original alignment** and all six sequences.

**a.** To what extent do the nucleotide sequences differ?

Pairwise nucleotide sequence identity ranges from **83.9% to 96.2%**, indicating substantial differences between some sequences and high similarity between others.

**b.** Which regions are conserved, and which exhibit high sequence variability?

Of the 1,611 alignment positions containing unambiguous nucleotides in all six sequences:

- **1,254 positions (77.8%)** are identical.
- **357 positions (22.2%)** are variable.

The distribution of conserved positions varies considerably across the alignment.

**c.** What are the phylogenetic relationships between the sequences?

Phylogenetic tree reconstruction is beyond the scope of the current workflow and represents a potential future extension.



### 3. Workflow overview

 


```mermaid
flowchart TD
    A["NCBI GenBank<br/>Reference sequence M21012"]
    B["GitLab<br/>Comparative sequence dataset"]

    A --> C["downloadAccession<br/>wget"]
    B --> D["downloadSequences<br/>wget"]

    C --> E["M21012.fasta"]
    D --> F["sequences.fasta"]

    E --> G["Nextflow Channels<br/>concat · collect"]
    F --> G

    G --> H["combineFasta<br/>cat"]
    H --> I["M21012_combined.fasta"]

    I --> J["mafft<br/>Multiple Sequence Alignment<br/>MAFFT 7.525 · Apptainer"]
    J --> K["M21012_mafft.fasta"]

    K --> L["trimAL<br/>Alignment Trimming<br/>trimAl 1.5.0 · Apptainer"]

    L --> M["M21012_mafft.fasta.trimmed.fasta"]
    L --> N["M21012_mafft.fasta_report.html"]

    M -.-> O["Downstream Evolutionary<br/>and Phylogenetic Analyses"]

    classDef source fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef process fill:#fef3c7,stroke:#d97706,color:#451a03
    classDef container fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef file fill:#f3f4f6,stroke:#6b7280,color:#111827
    classDef channel fill:#e0e7ff,stroke:#6366f1,color:#312e81
    classDef future fill:#f3e8ff,stroke:#9333ea,stroke-dasharray:5 5,color:#581c87

    class A,B source
    class C,D,H process
    class J,L container
    class E,F,I,K,M,N file
    class G channel
    class O future
```


<br>

### 4. Workflow Execution and Reproducibility

#### 4.1 Software Requirements

The workflow was successfully executed in the following environment:

| Software | Version | Purpose |
|---|---|---|
| Ubuntu | 24.04 LTS | Operating system |
| OpenJDK | 21 | Java runtime |
| Nextflow | 26.10.7 | Workflow orchestration (DSL2) |
| Apptainer | 1.6 | Container execution |
| MAFFT | 7.525 | Multiple sequence alignment |
| trimAl | 1.5.0 | Alignment trimming |

MAFFT and trimAl are executed in **version-pinned containers provided by the Galaxy Project** and do not require local installation.

GNU wget and internet access are required for sequence retrieval.

#### 4.2 Workflow Configuration

Execution settings are defined in `nextflow.config`, separating workflow logic from runtime configuration.

- **Container profiles:** Apptainer (default) and Singularity.
- **Parameterization:** Configurable reference accession and output directories.
- **Data caching:** Persistent storage of downloaded sequences.
- **Automated reporting:** Execution report, timeline, trace, and workflow DAG.

#### 4.3 Workflow Execution

Execute the workflow from the project directory:

```bash
nextflow run hepatitis.nf
```

To specify an alternative reference accession:

```bash
nextflow run hepatitis.nf --accession ACCESSION_ID
```

#### 4.4 Execution Reports

Nextflow automatically generates the following reports to document workflow execution and resource utilization:

| Report | Description |
|---|---|
| `execution_report.html` | Execution summary and resource utilization |
| `execution_timeline.html` | Process execution timeline |
| `execution_trace.txt` | Task-level execution metrics |
| `workflow_dag.html` | Directed acyclic graph of the workflow |

All execution reports are stored in the `reports/` directory.

#### 4.5 Output Files

| Output file | Description |
|---|---|
| `M21012_combined.fasta` | Combined nucleotide sequence dataset |
| `M21012_mafft.fasta` | Multiple sequence alignment |
| `M21012_mafft.fasta.trimmed.fasta` | Trimmed multiple sequence alignment |
| `M21012_mafft.fasta_report.html` | Alignment trimming report |

All analysis results are stored in the `output/` directory.

### 5. References and Acknowledgements

#### 5.1 Data Sources

**Prof. Dr.-Ing. Piotr Wojciech Dabrowski** - HTW Berlin, University of Applied Sciences.

The comparative nucleotide sequence dataset was retrieved from his publicly available GitLab repository `cq-examples`.

https://gitlab.com/dabrowskiw/cq-examples/-/blob/master/data/hepatitis_combined.fasta

**NCBI GenBank.** Hepatitis D Virus reference sequence, accession M21012.1.

https://www.ncbi.nlm.nih.gov/nuccore/M21012.1

#### 5.2 Software References

**Nextflow**

Di Tommaso, P. et al. (2017). Nextflow enables reproducible computational workflows. *Nature Biotechnology*, 35, 316-319.

https://doi.org/10.1038/nbt.3820

**MAFFT**

Katoh, K. & Standley, D. M. (2013). MAFFT multiple sequence alignment software version 7: improvements in performance and usability. *Molecular Biology and Evolution*, 30(4), 772-780.

https://doi.org/10.1093/molbev/mst010

**trimAl**

Capella-Gutiérrez, S., Silla-Martínez, J. M. & Gabaldón, T. (2009). trimAl: a tool for automated alignment trimming in large-scale phylogenetic analyses. *Bioinformatics*, 25(15), 1972 - 1973.

https://doi.org/10.1093/bioinformatics/btp348

**Apptainer (formerly Singularity)**

Kurtzer, G. M., Sochat, V. & Bauer, M. W. (2017). Singularity: Scientific containers for mobility of compute. *PLOS ONE*, 12(5), e0177459.

https://doi.org/10.1371/journal.pone.0177459

© 2026 Georg Sommer. All rights reserved.





















