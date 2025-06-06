Flu-GLUE provides a suite of alignment tools to facilitate the integration of new sequences into the project’s structured multiple sequence alignments. These tools help maintain consistency and biological accuracy, especially when aligning coding regions across divergent lineages.

## Overview

Two main alignment strategies are supported in the Flu Core Project:

1. **General-purpose MAFFT-based alignment** for flexible, unconstrained alignment of input sequences.
2. **Codon-aware BLAST-based alignment**, tailored for each genome segment and species, for reference-constrained alignment that preserves codon structure and annotation integrity.

These tools ensure that new sequences can be aligned in a biologically meaningful way, enabling downstream analyses like genotyping, mutation profiling, and phylogenetic reconstruction.

---

## 1. MAFFT-Based Alignment

The `fluMafftAligner` module uses the popular MAFFT program to align input sequences against each other without reference constraints. This is useful for:

- Quick exploratory alignments
- Aligning divergent sequences
- Visual inspection or manual curation

**Configuration Highlights:**

```
<mafftAligner>
  <alignmentReimporterModuleName>unconstrainedAlignmentImporter</alignmentReimporterModuleName>
</mafftAligner>
```

This tool is most appropriate when:

-   You are aligning sequences that do not map well to an existing reference.

-   You are assembling a preliminary dataset to assess quality or coverage.

-   You want a neutral method for comparison to reference-constrained alignments.

* * * * *

2\. Codon-Aware BLAST-Based Aligners
------------------------------------

For curated alignments of coding sequences, Flu-GLUE employs **codon-aware BLAST-based alignment modules**, organized by species and segment. These aligners preserve codon structure by anchoring the alignment to annotated features on reference sequences.

### Example: IDV Segment 1 Aligner

```
<compoundAligner>
  <aligners>
    <codonAwareBlastAligner>
      <featureName>IDV_PB2</featureName>
    </codonAwareBlastAligner>
    <blastAligner>
      <featureName>IDV_S1_whole_genome</featureName>
    </blastAligner>
  </aligners>
</compoundAligner>

```

This configuration uses a two-stage approach:

- **Codon-aware alignment** of the PB2 coding region.
- **Nucleotide-level alignment** of non-coding or flanking regions.

The results from both stages are **merged** to create a comprehensive alignment.

## Available Aligners

Codon-aware aligners are available for all genome segments and across all supported influenza species (IAV, IBV, ICV, IDV). For example:

- `idvCompoundAlignerS1.xml` — Segment 1 (PB2)
- `idvCompoundAlignerS2.xml` — Segment 2 (PB1)
- `idvCompoundAlignerS3.xml` — Segment 3 (PA)
- ...
- `iavCompoundAlignerS4.xml` — Segment 4 (HA), etc.

Each aligner:

- Is configured to use the correct gene annotation (`featureName`).
- Performs alignment in **coding regions** using codon-aware BLAST.
- Performs alignment in **non-coding regions** at the nucleotide level.
- Merges both alignments into a single, comprehensive result.

## Choosing the Right Aligner

| Use Case                                                  | Recommended Aligner                                |
|-----------------------------------------------------------|-----------------------------------------------------|
| Aligning new coding sequences from a known gene           | Codon-aware BLAST aligner                           |
| Exploratory alignment of divergent or mixed-content sequences | MAFFT aligner                                    |
| Aligning whole genomes with both coding and non-coding content | Compound aligners with both codon-aware and nucleotide stages |

## Related Topics

- [Genome Feature Definitions](../Genome-Feature-Definitions)
- [Reference Sequences](../Reference-Sequences)
- [Segment Recognition Tools](../Segment-Recognition-Tools)

* * * * *