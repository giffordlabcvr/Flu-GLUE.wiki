## Adding New Sequences

Flu-GLUE supports the integration of new influenza virus sequences from GenBank using curated import scripts organized by species and subtype.

### Curated Download Scripts

For influenza A (IAV) and B (IBV), curated `GLUE` scripts are provided for many individual subtypes and lineages. These scripts:

- Define an `ncbiImporter` module for each segment.
- Use NCBI Entrez search terms to retrieve complete genome sequences from GenBank.
- Import segment sequences into GLUE, with each segment placed in a separate source.

The main control files are:

- `iavDownloadCurated.glue` for IAV subtypes
- `ibvDownloadCurated.glue` for IBV lineages

Each control script contains multiple lines like:

```
# IAV subtype 'H5N7' (4 isolates)
#run file glue/build/genus/iav/download/downloadNcbiSequencesIavH5N7.glue

```

To activate downloads for a particular subtype:

1.  **Uncomment** the relevant `run file` lines for that subtype.

2.  **Run** the control script in the GLUE console:

