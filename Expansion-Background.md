# Expanding the Dataset

## Background

The Flu-GLUE core project includes a curated dataset derived from public GenBank records, covering representative sequences from influenza A, B, C, and D viruses. These sequences have been processed to standardize segment annotations, metadata, and genomic features, ensuring high-quality reference alignments and consistent downstream analysis.

While the core dataset is sufficient for many common use cases—such as comparative genomics, mutation frequency analysis, or phylogenetic reconstruction—it may not capture every sequence of interest for all users. For example, users may wish to:

- Add newly deposited GenBank sequences not yet integrated into the core.
- Incorporate internal or private sequence datasets (e.g., from surveillance programs).
- Extend metadata or annotations specific to a particular region, host, or clade.
- Perform analysis on specific viral lineages or outbreak datasets.

To support these needs, Flu-GLUE is designed to be extensible. New sequences can be added using a variety of tools provided by the GLUE framework, including modules for sequence import, validation, alignment, and metadata augmentation.

> The addition of new data does not modify the core project. Instead, users can build extension layers or filtering projects that incorporate custom datasets alongside the curated core, maintaining reproducibility and separation of concerns.

Continue reading to learn how to add your own sequences or update the dataset using automated import tools.


* * * * * 