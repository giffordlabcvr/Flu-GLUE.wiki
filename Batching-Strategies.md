> This page explains the **batch-based import strategy** used in Flu-GLUE filtering projects to manage large GenBank datasets efficiently and reproducibly.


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

Each module defined an `eSearchTerm` restricting by **submission or collection date**, e.g.:

```
<eSearchTerm>"Influenza A virus"[Organism] AND ("2020/01/01"[PDAT] : "2024/12/31"[PDAT])</eSearchTerm>

```





Example: IBV Batches
--------------------

Similarly, IBV data were partitioned into smaller sets to accommodate available resources:

| Module File | Date Range |
| --- | --- |
| `ibvNcbiImporter1970_2005.xml` | 1970--2005 |
| `ibvNcbiImporter2005_2010.xml` | 2005--2010 |
| `ibvNcbiImporter2010_2015.xml` | 2010--2015 |
| `ibvNcbiImporter2015_2018.xml` | 2015--2018 |
| `ibvNcbiImporter2018_2020.xml` | 2018--2020 |
| `ibvNcbiImporter2020_2024.xml` | 2020--2024 |

Each batch uses a **unique `sourceName`** in the module config to ensure the sequences are correctly labeled and tracked.

* * * * *

Batch Export
------------

After successful import and metadata normalization, each batch was exported to a tabular file using commands like:

```
export sequence --source iav-ncbi-2020_2024 --fields gb_primary_accession gb_collection_date iso_host ...

```

These batch-specific tables are later merged and passed to external tools or scripts (e.g. for isolate compression).

* * * * *

Next Steps
----------

Once batches have been imported and normalized, metadata values can be harmonized via inspection and iteration.

👉 Continue reading: [Iterative Metadata Normalization](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Iterative-Metadata-Normalization)



* * * * *