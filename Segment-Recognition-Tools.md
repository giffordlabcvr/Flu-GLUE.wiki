Flu-GLUE includes automated tools to recognize and assign influenza virus sequences to specific genome segments. These tools are built using GLUE's flexible module system and configured to detect segment identity based on sequence similarity.

## Overview

The eight genome segments of influenza A virus (IAV) vary in length, gene content, and evolutionary history. Segment recognition is a critical preprocessing step when dealing with large, unannotated datasets or when importing user-provided sequences of uncertain segment origin.

Flu-GLUE achieves segment recognition using the `blastSequenceRecogniser` module, which compares input sequences to a curated set of reference sequences for each genome segment. This module performs a nucleotide BLAST search and categorizes the input based on match scores.


* * * * *

## How It Works

Each segment recogniser is configured with:

- A set of **reference sequences** representing known segment variants (e.g. H1, H3, N1, N2, etc.).
- A set of **recognition categories**, each representing a specific segment (e.g. S1 = PB2, S4 = HA).
- A **minimum bit score threshold** to ensure reliable recognition.
- Custom BLAST parameters for optimized sensitivity.

When a sequence is submitted, it is:

1. BLASTed against all configured reference sequences.
2. Assigned to the **segment category** corresponding to the best-scoring hit that meets the threshold.
3. Labeled with the segment ID (e.g. `S4` for HA, `S6` for NA).

## Segment Mapping and Recognition Categories

The recognition system covers all eight IAV genome segments:

| Segment ID | Gene(s)    | Recognition Category | Description                         |
|------------|------------|----------------------|-------------------------------------|
| S1         | PB2        | 1                    | Polymerase basic protein 2          |
| S2         | PB1, PB1-F2| 2                    | Polymerase basic protein 1          |
| S3         | PA, PA-X   | 3                    | Polymerase acidic protein           |
| S4         | HA         | 4                    | Hemagglutinin                       |
| S5         | NP         | 5                    | Nucleoprotein                       |
| S6         | NA         | 6                    | Neuraminidase                       |
| S7         | M1, M2     | 7                    | Matrix proteins                     |
| S8         | NS1, NEP   | 8                    | Non-structural proteins             |

Each category includes multiple reference sequences to accommodate subtype diversity. For example, the HA segment (S4) includes H1 through H18 references, and NA (S6) includes N1 through N11.

## Example Use

Segment recognition can be performed via the command layer or automated workflows. Example:

```
module segmentRecogniser recognise my_input_sequence.fa
```

The module will report the most likely segment assignment along with BLAST statistics (bit score, identity, alignment length). This is useful in:

-   Filtering and preprocessing downloaded GenBank sequences

-   Identifying mislabeled or ambiguous sequences

-   Processing unannotated high-throughput data


* * * * *

Use in Filtering Projects
-------------------------

While this functionality is essential in the **filtering subprojects** used to build the core dataset, the recognisers have also been configured in the Flu Core Project to enable segment assignment on demand, particularly when working with user-supplied sequences.


* * * * *

Future Plans
------------

As the Flu-GLUE core project evolves, segment recognition will continue to be refined to:

-   Improve accuracy for divergent or reassorted sequences

-   Extend support to Influenza B, C, and D viruses

-   Integrate more closely with clade assignment and genotyping tools


* * * * *

Related Topics
--------------

-   Reference Sequences
-   Filtering Process
-   Genotyping Tools

* * * * *