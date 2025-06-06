Additional Processing
---------------------

### Purpose

After segment recognition and genotyping/classification, several key processing steps are performed to transform raw segment-level sequence data into a **clean, compressed, isolate-oriented dataset**. These steps ensure that only high-quality, standardized data are passed forward for integration into the Flu-GLUE core project.

* * * * *

### 1\. Metadata Consistency Checks

Sequences assigned to the same isolate (based on shared metadata) are checked for internal consistency. This step detects cases where:

-   The same isolate name appears with differing values for key fields (e.g. host, location, collection date).

-   GenBank inconsistencies might otherwise be merged into the same isolate incorrectly.

Where inconsistencies are found:

-   Warnings are logged for manual inspection.

-   In some cases, isolate grouping is suppressed to avoid data corruption.

⏩ *This process is now being migrated into GLUE's JavaScript scripting layer for tighter integration and greater transparency.*

* * * * *

### 2\. Completeness Assessment

Each isolate is evaluated for **genome completeness** by verifying whether all expected segments are present.

-   Expected segment counts vary by virus species:

    -   IAV / IBV / ICV: 8 segments

    -   IDV: 7 segments

Isolates are annotated as:

-   **Complete**, if all expected segments are present

-   **Incomplete**, otherwise

This status is tracked explicitly and can be used for downstream filtering or prioritization.

* * * * *

### 3\. Isolate Compression

To reduce redundancy and create an isolate-level view:

-   Sequences belonging to the same isolate (i.e., same metadata + all segments) are grouped.

-   A representative sequence is selected for each segment (e.g., longest sequence, or highest quality).

-   Redundant or conflicting records are excluded from final export.

⏩ *This process is also being migrated to GLUE's JavaScript layer and will update isolate-linked fields directly in the GLUE database.*

* * * * *

### 4\. Export of Cleaned Datasets

The final step is to export cleaned data into isolate-level tables for each influenza species:

-   **Complete Isolate Tables**: Only those isolates with all expected segments

-   **Incomplete Isolate Tables**: Useful for studies requiring broader inclusion

-   **Raw Segment Tables**: For reference and inspection

See:\
🔗 [Filtered Isolate Databases](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Filtered-Isolate-Databases) under *Expanding the Dataset*

* * * * *

### Future Enhancements

Some filtering logic---such as sequence similarity clustering or isolate selection by proximity---is under active development (e.g. `batch_blast_against_rsl`) and may be incorporated in future iterations.

Suggestions for improvement or contributions are welcome.

* * * * *