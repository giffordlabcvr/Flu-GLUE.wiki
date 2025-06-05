Dataset Filtering Projects: Overview and Rationale
--------------------------------------------------

<img src="images/flu-filter-logo.png" align="right" alt="flu-filter" width="260" />

### Why Filtering is Needed

Large quantities of influenza virus genome sequence data are available via [**GenBank**](https://www.ncbi.nlm.nih.gov/nuccore). However, GenBank is a broad repository for all domains of life and was not designed specifically for viral data. As a result, influenza researchers face several challenges when using GenBank records directly:

-   **Segmented Genome Handling** -- Each influenza segment is stored as a separate sequence entry, making it difficult to reconstruct complete genomes.

-   **Metadata Inconsistencies** -- Critical isolate-level information (e.g., sampling location, host species, collection date) is recorded in inconsistent or ambiguous ways.

-   **Quality Control Limitations** -- GenBank records vary in annotation quality, and errors or omissions can impair downstream analysis.

Flu-GLUE introduces a higher level of order by addressing these issues through a structured, reproducible filtering process.

* * * * *

### Purpose of Filtering Projects

The **dataset filtering projects** are standalone GLUE projects developed to support the **import, cleaning, normalization, and export** of large-scale influenza virus sequence data from GenBank. These projects serve as the **first step in preparing high-quality isolate datasets** for Flu-GLUE and related resources.

Although not required for routine Flu-GLUE use, these filtering projects are provided to support **transparency**, **reproducibility**, and **community reuse**.

* * * * *

### Why Use Separate Projects?

Each filtering project is kept lean and focused, with duplicated schema elements (e.g. features, references) to avoid cross-contamination with the Flu-GLUE core. This design achieves:

-   🔹 **Simplicity** -- Filtering logic is modular, readable, and portable.

-   🔹 **Separation of Concerns** -- Core datasets remain stable and curated, unaffected by exploratory or batch-level filtering.

-   🔹 **Reusability** -- Filtering projects can be easily adapted for new virus species or updated datasets.

-   🔹 **Resource Management** -- Filtering large datasets (e.g. IAV) was feasible even on constrained machines through batch-based workflows.

* * * * *

### Filtering Workflow Summary

The filtering pipeline includes the following stages:

1.  **Download from GenBank** using the `ncbiImporter` module and Entrez queries, with batching applied where needed.

2.  **GenBank XML Import and Parsing** using GLUE's `GenBankImporter`, populating metadata via configurable rules.

3.  **Interactive Metadata Curation**, particularly for host species (`iso_host`) and sampling location. Custom rules are iteratively refined in `GenbankXmlPopulator` modules.

4.  **Segment Identification and Genotyping** using constrained alignments and MLCA (where applicable).

5.  **Metadata Consistency & Completeness Checks** using custom JavaScript modules inside GLUE. These identify inconsistencies across segments from the same isolate, record completeness flags, and mark anomalies.

6.  **Isolate Compression and Export** performed via in-GLUE logic. Segment-level entries are merged into isolate-level tables, which can be filtered or exported.

7.  *(Previously)*: A **PERL-based console tool** was used for some of these steps. While partially superseded by GLUE-native functionality, it remains available for reference (see [Legacy Filtering Tool](#)).

