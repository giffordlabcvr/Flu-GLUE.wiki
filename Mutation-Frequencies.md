# Mutation Frequencies

Flu-GLUE can compute the frequency distribution of amino acids at specific positions within coding features of influenza virus proteins. This enables exploration of sequence conservation, functional constraint, and mutation hotspots across large datasets.

## Example: Calculating Frequencies at a Specific Site

The following command calculates amino acid frequencies at a specific codon position within the `HA` gene of IAV segment 4, based on the reference-constrained alignment:

```
GLUE> alignment AL_IAV_MASTER_SEGMENT_4 amino-acid frequency \
  -c -r REF_S4_IAV_H1_MASTER_NC_002017 -f HA -l 190 190
```

This command produces tabular output similar to:

```
+========+=======+===========+============+===============+
| feature| codon | aminoAcid | numMembers |  pctMembers   |
+========+=======+===========+============+===============+
| HA     | 190   | D         | 42         | 2.8           |
| HA     | 190   | E         | 1378       | 91.9          |
| HA     | 190   | G         | 79         | 5.3           |
+========+=======+===========+============+===============+

```

Command Breakdown
-----------------

-   **`alignment AL_IAV_MASTER_SEGMENT_4`**\
    Specifies the constrained alignment for IAV segment 4.

-   **`amino-acid frequency`**\
    Instructs GLUE to calculate amino acid usage at the specified codon site.

-   **`-c`**\
    Recursively includes all sequences in descendant sub-alignments.

-   **`-r REF_S4_IAV_H1_MASTER_NC_002017`**\
    Specifies the reference sequence used to define codon coordinates.

-   **`-f HA`**\
    Indicates the coding feature of interest (here, the HA gene).

-   **`-l 190 190`**\
    Focuses the analysis on codon position 190 within the feature.

Output Interpretation
---------------------

-   **feature**: The gene or coding region being analyzed.

-   **codon**: The position within the feature (using reference numbering).

-   **aminoAcid**: Observed amino acid residues at this site.

-   **numMembers**: Number of sequences with this residue at this position.

-   **pctMembers**: Proportion of aligned sequences with this residue.

Use Cases
---------

-   Identify conserved vs. variable sites in vaccine targets (e.g. HA or NA).

-   Compare amino acid usage across time or host species.

-   Evaluate mutation prevalence at known antigenic or drug-resistance sites.

> ⚠️ Accurate frequency calculations depend on high-quality alignments and appropriate reference and feature definitions. Flu-GLUE's core project provides curated resources to support this analysis.

Related Topics
--------------

-   [[Reference Sequences]]
-   [[Genome Feature Definitions]]
-   [[Alignment Tools]]

* * * * *