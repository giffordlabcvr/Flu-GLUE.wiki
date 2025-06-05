> This page describes the design principles behind the **minimal GLUE schemas** used in each filtering project. These schemas provide the structural foundation for importing, inspecting, and exporting GenBank data in a consistent and controlled manner.

* * * * *

Overview
--------

Each filtering project (e.g., for IAV, IBV, ICV, IDV) defines its own **simplified GLUE schema**, duplicating some elements from the Flu-GLUE core project but tailored specifically for GenBank XML parsing and early-stage metadata normalization.

This separation allows filtering projects to remain:

-   **Lightweight**: only including fields and relationships essential to filtering tasks

-   **Safe**: changes made during filtering do not affect the core project

-   **Transparent**: clearly documents how data were extracted and processed

* * * * *

Schema Goals
------------

-   Represent **one-to-one mappings** from GenBank metadata to structured fields

-   Preserve and expose **redundancy** in GenBank records (e.g., per-segment repetition)

-   Enable interactive **inspection and normalization** using GLUE's command layer

-   Support later-stage tools: e.g., segment recognition, genotyping, compression

* * * * *

Common Elements
---------------

While the exact schema may vary slightly between species, the following components are typical across filtering projects:

| Object | Description |
| --- | --- |
| `sequence` | Stores individual GenBank segment records; typically one per segment |
| `source` | Groups sequences by import batch (e.g., by year or time range) |
| `host` (or `iso_host`) | Captures the reported host of the isolate, normalized as needed |
| `feature` / `reference` | Simplified definitions to enable segment recognition |
| `segment` | Segment name or number (e.g., HA, NA, Segment 4) |
| `gb_*` fields | Raw metadata parsed directly from GenBank XML (e.g., `gb_country`, `gb_collection_date`) |


> Note: Some fields (e.g., `iso_host`, `iso_location`) are **flattened into the sequence object** initially, and de-duplicated later during compression.

* * * * *

Example: IDV Filtering Schema
-----------------------------

```
# Fields attached to sequence object
sequenceID
gb_primary_accession
gb_gi_number
gb_collection_date
gb_country
gb_isolate
iso_host
segment
```

Reference sequences are minimal and only used for:

-   Validating GenBank segment annotations

-   Supporting segment recognition (e.g., BLAST)

-   Constraining multiple sequence alignments (if required)

* * * * *

Rationale for Duplication
-------------------------

Although these schema components **duplicate** those in the core Flu-GLUE project, this is intentional:

-   It **avoids cross-contamination** with the curated core dataset

-   It **reduces system overhead**, improving performance during large-scale imports

-   It allows **faster iteration** on GenBank normalization rules without disrupting downstream tools

> Once data are filtered, cleaned, and compressed, a final **isolate-oriented export** is produced for integration into the main Flu-GLUE database.

* * * * *

Next Steps
----------

Once the schema is in place, the next stage is to:

-   Perform batch-wise imports using `GenBankImporter`

-   Inspect extracted metadata for irregularities

-   Iteratively improve parsing via module config updates

👉 Continue reading: [Batching Strategies](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Batching-Strategies)


* * * * *

