In Flu-GLUE, *genome features* represent biologically meaningful elements within influenza virus genomes---such as coding regions, domains, and known functional motifs. These definitions serve as the foundation for core analyses including:

-   Reference-constrained multiple sequence alignment

-   Mutation and substitution profiling

-   Genotyping using segment-specific phylogenies

-   Feature-aware sequence filtering and slicing

The Flu-GLUE core project includes standardized feature definitions for all major influenza virus genome segments. These definitions are curated based on expert knowledge and literature references and are associated with representative reference sequences.

* * * * *

Feature Definition Strategy
---------------------------

Each segment of the influenza genome is annotated with one or more features corresponding to viral proteins or coding domains. Feature definitions in Flu-GLUE include:

-   **Coordinates** relative to reference sequences

-   **Protein-level domains and motifs** (e.g., signal peptides, active sites)

-   **Post-translational modification sites**

-   **Variation and adaptation hotspots**

-   **Alternative reading frames and splice variants**

These definitions enable precise comparative genomic analyses and are integrated into the Flu-GLUE alignment and variation modules.


* * * * *

## Segment-Specific Feature Summaries

The following sections summarize important genome features by segment:

### **PB2** (aa 1-759)

-   **Structural Domains/Motifs**:
    -   **Cap-binding domain**: aa 318--483
    -   **Host adaptation domain**: aa 538-676
    -   **Nuclear localization signal (NLS)**: aa 687-759
-   **Pathogenicity**:
    -   **K627** in human strains (e.g., H5N1), **E627** in avian strains
-   **Post-translational Modifications**:
    -   **NEDDylation site**: K699
    -   **Phosphorylation site**: S742
-   **Interactions**:
    -   PB2 and NP interaction: D605, V606 (627 domain)

* * * * *

### **PB2-S1** (aa 1-510)

-   **Notable Feature**: Encodes first 495 aa of PB2; the rest via +1 S1 ORF
-   **Splice Site**: Conserved in human H1N1, not in swine-derived H1N1 or H3N2


* * * * *

### **PB1-F2** (aa 1-101)

-   **Variants**:
    -   Most H1N1 strains produce truncated 57aa protein or none.
    -   Full-length (87-101aa) in H3N2 and H5N1.
-   **Domains**:
    -   **N-terminal domain**: 1-40
    -   **C-terminal domain**: 50-87
    -   **Amphipathic helix**: aa 69-83
    -   **Mitochondrial targeting sequence**: aa 65-87
-   **Pathogenesis**:
    -   Key variants: N66S, L62, R75, R79, L82, I68, L69, V70


* * * * *

### **PA** (aa 1-716)

-   **Structural Domains**:
    -   **N-terminal endonuclease domain**: aa 1-198 (binds PB2)
    -   **C-terminal domain**: aa 254-716 (binds PB1)
    -   **NLS motifs**: aa 124-139 and 184-247
-   **Mutations**:
    -   H510A (affects endonuclease activity)
    -   V100P, P224S, N321K, I330V, R362K
-   **Conserved residues**: K328, E410, K461, E524, K536, K539, R566, N696


* * * * *

### **PA-X** (aa 1-252)

-   **Frameshift Motif**: UCC UUU C*GU C
-   **Mutant Variants**: V100I, N204S, R221Q, L229S
-   **Functional Regions**:
    -   C-terminal region: aa 192-252
    -   Residues critical for suppression of host gene expression: aa 233-252


* * * * *

### **HA** (aa 1-565)

-   **Subtypes**: 16 subtypes (Group 1: H1, H2, H5, etc.; Group 2: H3, H4, etc.)
-   **Domains**:
    -   **Signal peptide**: MKANLLVLLCALAAADA
    -   **Cleavage site (HACS)**: Sequence varies; linked to pathogenicity
    -   **Fusion peptide**: HA2 aa 1-23
    -   **Transmembrane region**: aa 529-549
-   **Key Variants**:
    -   Receptor-binding domain: Y98, W153, H183, Y195
    -   Sialic acid binding: E190D, G225D/E for H1N1; L226Q, G228S for H2/H3
-   **Post-translational Modifications**:
    -   Glycosylation sites: N27/N28, N40, N285, N303, N497, etc.
    -   Palmitolyation: C554, C561, C564
    -   Phosphorylation: T358


* * * * *


### **NP** (aa 1-498)

-   **Domains/Motifs**:
    -   **Basic loop**: aa 72-92
    -   **Flexible tail-loop**: aa 402-428
    -   **Nuclear export signal motifs**: aa 24-49, 183-197, 248-274
    -   **Nuclear localization signal motifs**: aa 3-13, 198-216
-   **Post-translational Modifications**:
    -   **Acetylation**: K31, K77, K90, K113, K229
    -   **Phosphorylation**: S9/Y10, Y78, S165, etc.
    -   **SUMOlyation**: K4, K7
    -   **Ubiquitination**: K184, K227, K273
-   **Virulence-Linked Residues**: A286, T347 (affect virulence in mice)


* * * * *


### **NA** (aa 1-454)

-   **Subtypes**: 9 subtypes (Group 1: N1, N4, N5, etc.; Group 2: N2, N3, etc.)
-   **Domains**:
    -   **N-terminal domain**: aa 1-74
    -   **Active site**: R118, D151, R152, R224, E276, etc.
    -   **Stalk domain**: ~50 aa
-   **Post-translational Modifications**:
    -   **Glycosylation sites**: N88, N146, N235, N365, N386, etc.
    -   **Phosphorylation**: S160/S164/S166
-   **Resistance Mutation**: N294S (oseltamivir resistance in H5N1)


* * * * *

### **M1** (aa 1-252)

-   **Conserved residues**: R76, R77, R78
-   **Post-translational Modifications**:
    -   **SUMOylation**: K242
    -   **Phosphorylation**: S2/T5, T9/Y10, T37, etc.


* * * * *

### **M2** (aa 1-97)

-   **Post-translational Modifications**:
    -   **Glycosylation**: N20
    -   **Palmitolyation**: C50
    -   **Phosphorylation**: S64/T65, S82, S93
    -   **Ubiquitination**: K78


* * * * *

### **NS1** (aa 1-230)

-   **Domains**:
    -   **RNA-binding domain**: aa 1-73
    -   **Effector domain**: aa 89-202
    -   **C-terminal tail**: aa 203-237
    -   **Nuclear export signal**: aa 137-146
-   **Post-translational Modifications**:
    -   **Acetylation**: K108
    -   **ISGylation**: K20, K41, K108, etc.
    -   **Phosphorylation**: S42, S48, T49, etc.
    -   **SUMOylation**: K219/K221
-   **Mutations**: E55K, L90I, I123V, etc.


* * * * *

### **NS3** (aa 1-194)

-   **Mutation**: D125G (corresponds to nucleotide substitution)


* * * * *

### **NEP** (aa 1-121)

-   **Domains**:
    -   **Helices**: aa 64-85, 94-115
    -   **Nuclear export signal**: aa 12-21, aa 85-94
-   **Phosphorylation sites**: S23/S24/S25


* * * * *