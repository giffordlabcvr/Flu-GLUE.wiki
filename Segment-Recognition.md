For all influenza types (A, B, C, D), **segment assignment** is carried out based on similarity to the reference set. This typically involves:

-   Running BLAST to compare each imported sequence to reference sequences

-   Assigning each sequence to a genome segment based on best match

-   Validating segment assignments using segment length, orientation, and other heuristics

This step ensures that sequences are grouped appropriately for downstream analysis and genotyping.