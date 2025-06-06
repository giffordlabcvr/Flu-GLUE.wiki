## Design Overview

Flu-GLUE is structured around a **minimal 'core' project**, which can be expanded with additional data and tools as needed. This **layered project structure** allows users to build on a robust foundation while adding specialized data and logic for specific research purposes. The **core project** includes:

1.  **[Influenza genome feature definitions](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Genome-Feature-Definitions)** that describe key regions in the genomes of all influenza species.
2.  **Reference genome sequences** for each species and subtype, ensuring comprehensive coverage.
3.  **Genome feature annotations** linked to the master reference sequences.
4.  A hierarchically arranged set of **multiple sequence alignments (MSAs)** representing sequence homology among reference sequences.

These core components support essential comparative genomics tasks such as **feature coverage mapping**, **alignment generation**, **genotyping**, **phylogenetic reconstruction**, **mutation frequency calculations**, and **mutation profiling**. This approach enables both **local instance setup** and **pre-built project deployment**, offering flexibility in how the system is used.

* * * * *