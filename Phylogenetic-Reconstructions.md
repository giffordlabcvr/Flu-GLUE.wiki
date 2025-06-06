# Phylogenetic Reconstructions

Flu-GLUE supports the generation of phylogenetic trees using **RAxML** via its internal module system. This functionality enables rapid and reproducible tree-building based on curated reference alignments or user-defined datasets.

## Tree Building with RAxML

GLUE's `raxmlPhylogenyGenerator` module is used to construct maximum likelihood trees with optional bootstrap support. Phylogenies can be generated from either:

- **Nucleotide alignments** (e.g. segment-level alignments or gene-specific subsets)
- **Amino acid alignments** (e.g. coding regions only)

Each phylogeny generation command typically specifies:

- An **alignment** (or subalignment)
- A **column selector** defining the region to analyze
- An **output path**
- The **output format**, e.g. `NEWICK_BOOTSTRAPS`

### Example Commands

Below is an illustrative example for generating phylogenies in other GLUE-based projects. In Flu-GLUE, similar steps can be followed using appropriate alignments and column selectors.

```bash
# Build a nucleotide phylogeny
generate nucleotide phylogeny ALIGNMENT_NAME \
  -s myColumnSelector_Nuc \
  -a -o results/my_tree_nuc.tree NEWICK_BOOTSTRAPS

# Build an amino acid phylogeny
generate amino-acid phylogeny ALIGNMENT_NAME \
  -s myColumnSelector_AA \
  -a -o results/my_tree_aa.tree NEWICK_BOOTSTRAPS

Use Cases in Flu-GLUE
---------------------

Out of the box, Flu-GLUE includes reference alignments for each segment across supported influenza types (IAV, IBV, ICV, IDV). Users may:

-   Generate segment-specific trees based on reference sequences

-   Define their own **column selectors** to focus on conserved regions or gene subregions

-   Add custom sequences to build phylogenies including new isolates

> ⚠️ *Note:* In a clean install, tree-building will be limited to the available reference sequences unless users import additional sequences or define new alignments.

Output Options
--------------

RAxML output is typically written in **Newick format** with optional **bootstrap support**, enabling downstream visualization or further analysis. You can specify output format and location using the `-o` option.

Related Topics
--------------

-   Reference Sequences
-   Genome Feature Definitions
-   Alignment Tools

* * * * *