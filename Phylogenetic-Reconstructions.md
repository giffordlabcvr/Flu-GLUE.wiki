# Phylogenetic Reconstructions

Flu-GLUE includes support for generating phylogenetic trees using the [RAxML](https://cme.h-its.org/exelixis/web/software/raxml/index.html) maximum likelihood algorithm. This functionality is integrated through GLUE’s `raxmlPhylogenyGenerator` module and can be used to infer trees from nucleotide or amino acid alignments.

## Quick Start: Feature-Based Trees

For most users, the easiest way to generate a phylogenetic tree is to specify a **feature** (e.g. `HA`, `NA`, `PB1`) from the reference genome:

```
generate nucleotide phylogeny <alignmentName> \
  -r <relRefName> -f <featureName> \
  -a -o trees/mytree.tree NEWICK_BOOTSTRAPS
```

Advanced Control with Column Selectors
--------------------------------------

Alternatively, **column selector modules** can be used for fine-grained control over which parts of an alignment are included in the tree. This is useful for:

-   Analyzing custom regions (e.g. conserved domains, codon positions).
-   Performing recombination-aware analyses.
-   Replicating published tree partitions.

```
generate amino-acid phylogeny <alignmentName> \
  -s <selectorName> \
  -a -o trees/mytree_aa.tree NEWICK_BOOTSTRAPS
```

Output Options
--------------

Trees are written in **Newick format** by default. GLUE also supports:

-   Bootstrapped trees (`NEWICK_BOOTSTRAPS`)

-   Exporting to files (`-o <file>`)

-   Saving algorithmic data to a working directory (`-d <directory>`)

These trees can be visualized with external tools such as FigTree or iTOL.

Requirements
------------

RAxML must be installed and accessible to GLUE for tree-building functionality to work. Consult the GLUE documentation for installation and path configuration.

Related Topics
--------------

-   [[Reference Sequences]]
-   [[Genome Feature Definitions]]
-   [[Alignment Tools]]

* * * * * 