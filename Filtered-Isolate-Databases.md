The following tables are derived from the filtering projects described in this section. Each table is a **curated output** containing standardized, isolate-level metadata for a major species of influenza virus.

> These datasets are useful for comparative studies, dataset subsetting, downstream visualization, and reproducible sequence selection.

| Influenza Virus Species | Sequence Entries File | Complete Genome Isolates | Incomplete Genome Isolates |
| --- | --- | --- | --- |
| Influenza A virus | [Sequence Entries](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/filter/db/gb_entries/iav-all-combined.tsv) | [Complete Genome Isolates](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/filter/db/isolates/iav_complete_isolates.tsv) | [Incomplete Genome Isolates](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/filter/db/isolates/iav_incomplete_isolates.tsv) |
| Influenza B virus | [Sequence Entries](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/filter/db/gb_entries/ibv-all-combined.tsv) | [Complete Genome Isolates](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/filter/db/isolates/ibv_complete_isolates.tsv) | [Incomplete Genome Isolates](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/filter/db/isolates/ibv_incomplete_isolates.tsv) |
| Influenza C virus | [Sequence Entries](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/filter/db/gb_entries/icv-genbank-processed.tsv) | [Complete Genome Isolates](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/filter/db/isolates/icv_complete_isolates.tsv) | [Incomplete Genome Isolates](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/filter/db/isolates/icv_incomplete_isolates.tsv) |
| Influenza D virus | [Sequence Entries](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/filter/db/gb_entries/idv-genbank-processed.tsv) | [Complete Genome Isolates](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/filter/db/isolates/idv_complete_isolates.tsv) | [Incomplete Genome Isolates](https://github.com/giffordlabcvr/Flu-GLUE/blob/main/filter/db/isolates/idv_incomplete_isolates.tsv) |

### How Were These Tables Generated?

Each entry in these isolate tables represents a **consolidated view of all available segments** for a given isolate name (e.g. `A/Hong_Kong/1/1968`). The underlying data were:

-   Extracted from GenBank XML

-   Normalized using GLUE configuration rules

-   Annotated with derived fields (e.g. segment completeness, date format status)

-   Compressed to remove redundant or duplicate entries

-   Exported from within the filtering GLUE project or an external script

> See the [[Additional Processing]] and [[Overview and Rationale]] pages for further explanation of the processing steps.

* * * * *

