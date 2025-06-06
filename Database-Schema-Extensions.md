Database Schema Extensions
==========================

The Flu-GLUE project extends the core GLUE schema to support rich, isolate-oriented metadata and standardized sequence information. These extensions enable nuanced querying, analysis, and data curation tailored to influenza virus genomes.

This page provides an overview of the schema extensions implemented in the Flu-GLUE core project.

* * * * *

Overview of Custom Tables
-------------------------

### `isolate`

The `isolate` table represents virus isolates and stores key contextual metadata associated with them. Each isolate may be associated with multiple sequences, corresponding to different segments or sequencing efforts.

| Field | Type | Description |
| --- | --- | --- |
| `isolate_id` | `VARCHAR` | Unique identifier for the isolate |
| `iso_host` | `VARCHAR` | Host species (as free text; taxonomic linkage not yet implemented) |
| `iso_source` | `VARCHAR` | Description of the biological sample or material |
| `iso_country` | `VARCHAR` | Country of sampling |
| `iso_region` | `VARCHAR` | Broader geographical region (e.g. continent or WHO region) |
| `iso_year` | `INTEGER` | Year of sample collection |
| `iso_month` | `VARCHAR` | Month of sample collection (string-based to handle partial dates) |
| `iso_day` | `INTEGER` | Day of sample collection |
| `lab_host` | `VARCHAR` | Laboratory host if passaging occurred |
| `cg_subtype` | `VARCHAR` | Consensus genotype-level subtype assignment |
| `gb_subtype` | `VARCHAR` | Subtype as annotated in the GenBank record |
| `complete_genome` | `BOOLEAN` | True if all 8 segments are represented by complete sequences |


Extensions to Existing Tables
-----------------------------

### `sequence`

Additional fields in the `sequence` table capture metadata extracted from GenBank records and annotations derived during preprocessing.

| Field | Type | Description |
| --- | --- | --- |
| `full_name` | `VARCHAR` | Full definition line from GenBank |
| `gb_primary_accession` | `VARCHAR` | Primary GenBank accession |
| `gb_accession_version` | `VARCHAR` | Full GenBank accession.version string |
| `gb_create_date` | `DATE` | Date the GenBank record was created |
| `gb_update_date` | `DATE` | Date the GenBank record was last updated |
| `length` | `INTEGER` | Nucleotide sequence length |
| `pubmed_id` | `VARCHAR` | Linked PubMed ID, if available |
| `species` | `VARCHAR` | Influenza virus species (e.g. IAV, IBV, ICV, IDV) |
| `gb_segment` | `INTEGER` | Segment number according to GenBank |
| `rec_segment` | `VARCHAR` | Inferred segment identity (e.g. "4" for HA), assigned during cleanup |
| `rec_subtype` | `VARCHAR` | Inferred subtype relevant to this segment (e.g. H1, N1, etc.) |
| `variation_present` | `BOOLEAN` | True if sequence carries known amino acid variation sites |


### `alignment`

The alignment table includes additional fields supporting downstream analyses such as genotyping and phylogenetics.

| Field | Type | Description |
| --- | --- | --- |
| `clade_category` | `VARCHAR` | Category label for clade assignments (e.g. `HA_SUBTYPE`, `NA_SUBTYPE`) |
| `phylogeny` | `CLOB` | Serialized Newick tree string for constrained alignments |


### `member_floc_note`

The `member_floc_note` table extension allows per-member annotation of coding feature coverage in constrained alignments.

| Field | Type | Description |
| --- | --- | --- |
| `ref_nt_coverage_pct` | `DOUBLE` | Percentage of the reference coding region covered in this sequence |


Linkages Between Tables
-----------------------

To support isolate-level views and downstream querying, the following relationships are established:

-   `isolate` ↔ `sequence`: One-to-many --- a single isolate can be linked to multiple segment sequences.

-   `sequence` ↔ `flu_replacement_sequence`: One-to-many --- tracks linkage between sequences and identified amino acid changes (defined in extension layers).

-   `alignment` ↔ `sequence`: One-to-many --- allows sequences to be linked to specific alignments (native GLUE functionality).

* * * * *

Rationale
---------

These schema extensions were designed to:

-   **Enable isolate-oriented analysis**, grouping sequences by viral isolate with rich contextual metadata.

-   **Support curation workflows**, by making all relevant GenBank metadata directly queryable.

-   **Facilitate flexible and automated genotyping**, through segment-specific subtype fields and clade categorization.

-   **Bridge between raw sequence data and comparative analyses**, such as phylogenetics or variation profiling.

