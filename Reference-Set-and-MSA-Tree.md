> This page outlines how curated reference sequences and multiple sequence alignments are used within each filtering project to support **segment recognition** and, where implemented, **MLCA-based genotyping**.

Purpose
-------

To effectively process influenza virus sequence data during the filtering stage, each project includes:

-   A **reference set** of curated sequences representing known diversity across genome segments

-   A **simple alignment tree structure**, used together with **reference-constrained alignments** to support **MLCA-based genotyping** for selected segments

-   In most cases, a **BLAST-based segment recognition** step that identifies segment identity based on similarity to references

> ⚠️ **Note**: At this stage, we do **not** perform feature annotation as part of the cleanup process. That is handled later within the Flu-GLUE core project.

* * * * *

Reference Sequences
-------------------

Each filtering project contains a carefully selected set of reference sequences that:

-   Cover **all expected genome segments** for the target virus species

-   Serve as the basis for **segment recognition**, using BLAST or other similarity-based methods

-   Act as **alignment constraints** where MLCA genotyping is implemented

Reference sequences are stored in the GLUE database and associated with known segments and (where applicable) clades.

* * * * *

Segment Recognition
-------------------

For all influenza types (A, B, C, D), **segment assignment** is carried out based on similarity to the reference set. This typically involves:

-   Running BLAST to compare each imported sequence to reference sequences

-   Assigning each sequence to a genome segment based on best match

-   Validating segment assignments using segment length, orientation, and other heuristics

This step ensures that sequences are grouped appropriately for downstream analysis and genotyping.

* * * * *

MLCA Genotyping (Selected Segments Only)
----------------------------------------

For some virus species (e.g., IDV), **genotyping** of specific segments is implemented at the filtering stage using GLUE's **MLCA (Maximum Likelihood Clade Assignment)** framework.

This requires:

-   A **reference-constrained multiple sequence alignment** for the segment of interest

-   A **phylogenetic tree** of clade-defining sequences

-   A defined **alignment tree structure** in GLUE (see **[here](https://github.com/giffordlabcvr/gluetools/wiki/Alignments-and-Alignment-Trees#alignment-trees)** for details), linking the root alignment to the constrained segment alignment

At present, **IAV genotyping via MLCA** is not yet implemented in the filtering projects. For IAV, **BLAST-based clade assignment** is used on selected segments (notably 4 and 6).

* * * * *

Alignment Tree
--------------

An **alignment tree** is only defined when required for MLCA. It serves to:

-   Organize the reference-constrained alignment under a parent node (typically `AL_ROOT`)

-   Enable GLUE's tree-based genotyping modules to operate correctly

Example (for IDV segment 4):

```
AL_ROOT
└── AL_IDV_SEG4  (reference-constrained alignment for genotyping; clade category = species)
    ├── AL_IDV_SEG4_D660       (D/660 subtype; REF_IDV_S4_KF425669)
    ├── AL_IDV_SEG4_Yama2016   (D/Yama2016 subtype; REF_IDV_S4_LC270268)
    ├── AL_IDV_SEG4_Yama2019   (D/Yama2019 subtype; REF_IDV_S4_LC494108)
    └── AL_IDV_SEG4_DOK        (D/OK subtype; REF_IDV_S4_KF425655)
```

Each child alignment is reference-constrained using a designated subtype reference sequence. These subtype-level alignments are used to assign genotypes via Maximum Likelihood Clade Assignment (MLCA).

* * * * *
