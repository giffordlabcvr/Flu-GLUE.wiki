> This page describes how influenza virus sequence data were retrieved from GenBank using GLUE's built-in functionality. These steps form the **entry point** for each dataset filtering project.

* * * * *

Overview
--------

Influenza virus sequences were downloaded directly from **NCBI's GenBank nucleotide database (nuccore)** using the `ncbiImporter` module provided by the GLUE framework.

Each filtering project (for IAV, IBV, ICV, IDV) includes a configuration for this module, allowing **scripted, reproducible retrieval** of public data using NCBI's E-utilities API.

* * * * *

Key Features of `ncbiImporter`
------------------------------

-   Supports **GENBANK_XML** format for rich metadata extraction

-   Accepts custom **Entrez search terms** for fine-tuned taxonomic queries

-   Automatically batches large downloads to comply with NCBI limits

-   Stores downloaded sequences as `sequence` objects in the GLUE database

-   Assigns a custom `sourceName` for traceability of batch origin

* * * * *

Example: IDV Sequence Download
------------------------------

The command script below (`idvDownloadNuccore.glue`) illustrates a typical download and import operation:

```
# Delete any existing importer module
delete module idvNcbiImporter

# Create importer module from XML config
create module -f modules/idv/download/idvNcbiImporter.xml

# Run the import
module idvNcbiImporter import

# Export the imported source (optional)
export source idv-ncbi-nuccore

```

And the corresponding XML configuration (`idvNcbiImporter.xml`):

```
<ncbiImporter>\
  <giNumberFieldName>gb_gi_number</giNumberFieldName>\
  <sequenceFormat>GENBANK_XML</sequenceFormat>\
  <sourceName>idv-ncbi-nuccore</sourceName>\
  <eSearchTerm>"Deltainfluenzavirus"[Organism]</eSearchTerm>\
  <sequenceIdField>PRIMARY_ACCESSION</sequenceIdField>\
  <eSearchRetMax>1000000</eSearchRetMax>\
  <eFetchBatchSize>800</eFetchBatchSize>\
</ncbiImporter>

```

Batching Strategy for Large Datasets
------------------------------------

For larger datasets (notably **Influenza A virus**), download had to be **split into smaller batches** to avoid exceeding memory and API limits.

This was achieved by:

-   Defining **multiple `ncbiImporter` modules** per project

-   Restricting each import by **submission date range** (e.g., `2000/01/01` to `2001/12/31`)

-   Assigning a unique `sourceName` for each batch (e.g., `iav-ncbi-2000-2001`)

This allowed data to be processed in **manageable chunks**, enabling reliable import, inspection, and validation within memory-constrained environments.

* * * * *

Key Parameters Explained
------------------------

| Parameter | Description |
| --- | --- |
| `<eSearchTerm>` | A standard NCBI **Entrez text query** targeting a virus group. E.g., `"Influenza A virus"[Organism]` |
| `<sequenceFormat>` | Specifies that GenBank XML should be downloaded for rich metadata parsing |
| `<sourceName>` | Sets the `source.name` field in GLUE for all sequences in a batch |
| `<sequenceIdField>` | Specifies whether to use GI number or primary accession as the `sequenceID` |
| `<eSearchRetMax>` | Maximum number of matching sequences to return |
| `<eFetchBatchSize>` | Controls how many records are retrieved per API call |

* * * * *