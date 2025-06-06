# Reference Sequences

Flu-GLUE uses a curated set of **reference sequences** to anchor genome feature definitions and provide a consistent coordinate system for sequence alignment, genotyping, and comparative analysis. These references are central to how Flu-GLUE organizes and interprets influenza virus genome data.

## Role of Reference Sequences

Reference sequences serve as the backbone of the Flu-GLUE resource. They enable:

- **Consistent genome annotation** using a standardized set of features mapped to each reference.
- **Reference-constrained multiple sequence alignments**, ensuring comparable coordinate systems across taxa.
- **Maximum-likelihood clade assignment (MLCA)** and genotyping of user-provided or public influenza virus sequences.
- **Variant and mutation profiling**, where residues are interpreted relative to standardized positions on reference proteins.

## Criteria for Reference Selection

Reference sequences are selected based on:

- **Completeness** and high sequence quality.
- **Representativeness** of major lineages or subtypes.
- **Historical and biological relevance**, e.g., well-studied strains or WHO reference strains.
- **Minimal ambiguity** and annotation consistency.

Separate references are provided for each of the eight influenza virus genome segments (PB2, PB1, PA, HA, NP, NA, M, NS), across multiple lineages and species:

- **Influenza A virus (IAV)**: includes H1N1, H3N2, avian, swine, and other major lineages.
- **Influenza B virus (IBV)**: includes representatives from B/Victoria and B/Yamagata lineages.
- **Influenza C (ICV)** and D (IDV) viruses**: reference sets where sufficient data are available.

## Organization and Naming

Reference sequences are stored within the `reference` table in GLUE. Each reference sequence:

- Has a unique `name`, often indicating the virus subtype, segment, and lineage.
- Is associated with a single segment.
- May include additional metadata and annotations.
- Forms the coordinate system for a reference-constrained alignment of related sequences.

Example reference names might include:

- `REF_IAV_H1N1_HA_1918`
- `REF_IBV_Victoria_NA`
- `REF_IDV_HEF`

## Working with Reference Sequences

Reference sequences can be browsed and exported from the GLUE command layer:

```
list reference
show reference REF_IAV_H1N1_HA_1918
```

You can also export a reference sequence to FASTA:

```
fastaExporter export reference REF_IAV_H1N1_HA_1918 --file ref_H1N1_HA_1918.fasta
```
Feature annotations associated with each reference can be listed using:


```
list feature-location --where "refSequence.name = 'REF_IAV_H1N1_HA_1918'"
```

## How References Are Used


The reference sequences underpin several major Flu-GLUE capabilities:

-   **Genome feature definitions**: Coding regions, structural elements, and functional motifs are mapped to specific nucleotide and amino acid coordinates.

-   **Clade assignment**: The MLCA method compares input sequences to a reference-aligned phylogeny for genotype/subtype assignment.

-   **Mutation profiling**: Amino acid replacements are defined relative to the reference sequence, enabling automated screening of substitutions.

## Related Topics

-   Genome Feature Definitions
-   Segment Recognition
-   Genotyping Tools
-   Mutation Profiling

* * * * *