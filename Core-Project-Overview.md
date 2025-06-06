The **Flu Core Project** is the foundation of the Flu-GLUE resource. It provides a curated, structured dataset that supports comparative genomic analysis of all four recognized **influenza virus species**:

-   **Influenza A virus (IAV)**

-   **Influenza B virus (IBV)**

-   **Influenza C virus (ICV)**

-   **Influenza D virus (IDV)**

This core project includes all the elements required to explore influenza virus genomes using the GLUE framework --- reference sequences, feature annotations, alignments, and pre-configured modules --- and can be used directly or extended to support custom analyses and data integrations.

* * * * *

Purpose and Scope
-----------------

The Flu Core Project is designed to:

-   Serve as a **stable, pre-built resource** for immediate influenza virus analysis

-   Provide a **standardized foundation** for tools like genotyping, mutation profiling, and segment recognition

-   Support extension through **filtered isolate databases** and **user-driven customization**

-   Promote **decentralized collaboration** by offering a self-contained dataset that can be cloned, modified, and re-shared

* * * * *

Included Data and Structures
----------------------------

The core project includes:

-   🧬 **Standardized genome feature definitions** for all eight segments across all four virus species

-   🧪 **Reference sequences** representing known diversity for each segment

-   🧭 **Reference-constrained multiple sequence alignments (MSAs)** for several segments

-   📦 **Isolate records** with curated metadata for selected strains

-   🧱 A custom **schema extension** to support influenza-specific fields and concepts\
    → See: [Database Schema Extensions](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Database-Schema-Extensions)

These structures provide a framework for analyzing sequence variation, assigning genotypes, and comparing virus evolution across segments and species.

* * * * *

Preconfigured Tools and Modules
-------------------------------

The Flu Core Project comes with several pre-built tools, ready for use:

-   ✅ **Genotyping via MLCA** (maximum likelihood clade assignment)

    -   Fully implemented for **IBV**, **ICV**, and **IDV**

    -   Planned for **IAV** (segments 4 and 6 are priorities)

-   🔍 **Segment recognition** for assigning sequences to genome segments

-   📊 **Mutation profiling** tools for selected segments and virus types

-   📤 Modules for **sequence export**, **alignment slicing**, and **variation tracking**

→ See the [Genotyping Tools](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Genotyping-Tools) and [Mutation Profiling](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Mutation-Profiling) pages for more.

* * * * *

Intended Use Cases
------------------

The core project is designed for:

-   🧬 **Researchers** investigating genome evolution, constraint, and genotype-phenotype relationships

-   🧑‍🔬 **Public health analysts** developing local surveillance or outbreak tracking pipelines

-   🧑‍💻 **Tool developers** extending GLUE with new scripts, datasets, and workflows

Users can:

-   Use the project **as-is** for small-scale comparative studies

-   Extend it with additional sequences or metadata

-   Integrate it into broader platforms via Docker or scripting interfaces

* * * * *

Relationship to Filtering Projects
----------------------------------

The **core project** includes only a small, curated reference set. It is designed to be extended by:

-   Filtered isolate databases derived from **GenBank** (see: [Filtered Isolate Databases](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Filtered-Isolate-Databases))

-   Project-specific layers (e.g. for surveillance, outbreak analysis, or drug resistance)

This separation ensures that **public data ingestion** and **quality control** are modular and reproducible, while the core remains **stable and well-documented**.

* * * * *

Where to Go Next
----------------

-   🚀 **Getting started with exploration**? → [Usage Overview](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Usage-Overview)

-   🔧 **Want to add sequences?** → [Expanding the Dataset](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Expansion-Background)

-   🧠 **Learn how data is structured** → [Database Schema Extensions](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Database-Schema-Extensions)

-   🧬 **Run genotyping or profiling** → [Genotyping Tools](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Genotyping-Tools) | [Mutation Profiling](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Mutation-Profiling)

* * * * *
