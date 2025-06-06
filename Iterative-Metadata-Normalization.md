> This page describes how metadata from GenBank records was systematically **inspected, standardized, and normalized** across sequence batches using an iterative workflow within each filtering project.

* * * * *

Why Normalize Metadata?
-----------------------

Raw metadata fields in GenBank (e.g., host, collection date, location) are often inconsistent, ambiguous, or non-standardized. This can hinder:

-   Downstream querying and epidemiological analysis

-   Accurate linkage of segments to the correct isolate

-   Cross-batch consistency in large datasets

A robust normalization process ensures that all sequences conform to a **consistent internal schema** with harmonized field values.

* * * * *

Workflow Overview
-----------------

After importing a sequence batch using the `GenBankImporter` module, metadata was **reviewed and normalized** in the following steps:

### 1\. Interactive Review

GLUE's database query system (`list sequence -w ...`) was used to:

-   List unique values of problematic fields

-   Identify common inconsistencies or ambiguous values

-   Spot malformed or incomplete entries

Typical fields reviewed:

-   `iso_host`

-   `iso_location`

-   `gb_collection_date`

-   `segment`

* * * * *

### 2\. Rule Development

Once anomalies were identified, conversion rules were written into the `GenbankXmlPopulator` module configuration. For example:

-   Mapping common names (e.g., `"pig"`) → `"Sus scrofa"`

-   Mapping vague descriptors (e.g., `"bird"`) → `"Aves"`

-   Tagging environmental samples as `"environmental"` or `"unknown"`

-   Normalizing date formats to ISO 8601

-   Cleaning whitespace or correcting typos

These rules were encoded as XML `<override>` or `<convert>` directives targeting the problematic fields.

* * * * *

### 3\. Re-import and Re-check

With updated rules in place:

-   The batch was **re-imported** using the `GenBankImporter` module

-   Queries were **re-run** to confirm that inconsistencies had been resolved

-   Additional rounds of rule tuning and re-importing were performed as needed

This **iterative process** allowed for progressive refinement of metadata quality.

* * * * *

Example: Host Normalization
---------------------------

An excerpt from the `GenbankXmlPopulator` config might look like:

```
<valueConverter>
	<matchPattern>.*[mM]andarin [dD]uck.*</matchPattern>
	<outputTemplate>Aix galericulata</outputTemplate>
</valueConverter>
			  
<valueConverter>
	<matchPattern>.*duck; Anas sp.*</matchPattern>
	<matchPattern>.*Anas sp. (duck).*</matchPattern>
	<matchPattern>.*Duck(Anas sp.).*</matchPattern>
	<matchPattern>.*^[Dd]abbling [dD]uck$.*</matchPattern> 
	<matchPattern>.*[dD]omesticated [dD]uck.*</matchPattern>
	<matchPattern>.*Anas platyrhynchos x Anas acuta.*</matchPattern> 
	<outputTemplate>Anas sp.</outputTemplate>
</valueConverter>

```

These rules ensure uniformity across all sequence entries in all batches.

* * * * *

Notes on Segment Field
----------------------

Although GenBank often includes segment-specific annotations, the `segment` field was independently validated later in the pipeline using GLUE's segment recognition tools. Metadata inconsistencies in this field were typically flagged rather than manually corrected.

* * * * *

When Is a Batch "Clean"?
------------------------

A batch was considered clean when:

-   All targeted metadata fields had **fully standardized values**

-   There were **no obvious ambiguities** or **null values** that could impact downstream grouping

-   Normalization rules had been tested on multiple entries with consistent results

Once clean, the batch was processed for classification and then exported.

* * * * *

Automation Potential
--------------------

In future versions of the workflow, **metadata normalization rules** may be separated from project config and stored in reusable rule sets (e.g. in a GLUE module or JSON file) to enable easier cross-project standardization.

* * * * *

👉 Continue reading: [Reference Set and MSA Tree](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Reference-Set-and-MSA-Tree)

* * * * *