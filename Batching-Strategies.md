Batching Strategies
===================

> This page explains the **batch-based import strategy** used in Flu-GLUE filtering projects to manage large GenBank datasets efficiently and reproducibly.

* * * * *

Why Batching?
-------------

Influenza virus sequence data in GenBank can be **massive**, especially for widely sequenced species like Influenza A (IAV) and Influenza B (IBV). Attempting to download and process the entire dataset in one go is often impractical, particularly on machines with limited memory or compute resources.

**Batching** addresses this by:

-   Preventing memory exhaustion or import failure

-   Allowing incremental metadata inspection and correction

-   Making the process restartable in case of errors

-   Providing fine-grained auditability of the data import history

* * * * *

How It Works
------------

Each batch is implemented as a separate GLUE module of type `ncbiImporter`, with its own:

-   **Date range restriction** (using NCBI Entrez search terms)

-   **Source name**, ensuring that sequences from each batch are kept distinct

-   **Output file**, used for metadata review and isolate-level reconstruction

Batches are imported sequentially, typically in chronological order. After each batch is imported, it undergoes:

1.  **Metadata review**

2.  **Schema normalization**

3.  **Export to tabular format**

These tables are later **concatenated** and **parsed** to construct the final isolate database.

* * * * *

Example: IAV Batches
--------------------

The IAV dataset was imported in the following batches, each covering a distinct time period:

| Module File | Date Range |
| --- | --- |
| `iavNcbiImporter1970_1990.xml` | 1970--1990 |
| `iavNcbiImporter1990_2005.xml` | 1990--2005 |
| `iavNcbiImporter2005_2010.xml` | 2005--2010 |
| `iavNcbiImporter2010_2015.xml` | 2010--2015 |
| `iavNcbiImporter2015_2020.xml` | 2015--2020 |
| `iavNcbiImporter2020_2024.xml` | 2020--2024 |

