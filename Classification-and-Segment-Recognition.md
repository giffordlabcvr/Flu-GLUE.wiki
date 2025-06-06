Classification and Segment Recognition
--------------------------------------

### Purpose

During the filtering stage, each sequence imported from GenBank must be:

-   **Assigned to a genome segment**, since GenBank stores segments separately.

-   **Classified by subtype or clade**, where possible, to enable segment consistency checks and isolate grouping.

These steps ensure that downstream isolate construction and data integration are based on biologically meaningful groupings.

* * * * *

### Segment Assignment

In all filtering projects, segment assignment is performed using GLUE's built-in **segment recognition module**. This tool compares input sequences against a reference set and assigns the most likely genome segment.

-   For more details on the algorithm and configuration, see\
    🔗 [Segment Recognition (Flu Core Project)](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Segment-Recognition)

#### Implementation Notes

-   The reference set used in each filtering project is described in the [Reference Set and MSA Tree](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Reference-Set-and-MSA-Tree) section.

-   Segment assignment is a **required pre-processing step** before sequences are eligible for inclusion in the isolate database.

* * * * *

### Genotyping (MLCA)

In some filtering projects, **MLCA (Maximum Likelihood Clade Assignment)** is used to assign genotypes or clades.

-   This is currently implemented only for selected segments and virus species (e.g., Segment 4 in IDV).

-   For the majority of sequences (e.g., IAV segments), **BLAST-based assignment** is used instead, pending future expansion of MLCA support.

For details on the MLCA method and its configuration, see:\
🔗 [MLCA Genotyping (Flu Core Project)](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Genotyping-Tools)

* * * * *

### Integration with Filtering Logic

Once segment and genotype assignments are made:

-   Sequences are grouped into isolates.

-   Isolates with **incomplete genomes** (i.e., fewer than all expected segments) are flagged but retained.

-   Metadata consistency checks and isolate-level compression (see [Additional Processing](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Additional-Processing)) are performed after classification.

* * * * *