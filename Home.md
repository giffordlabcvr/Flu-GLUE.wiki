## Welcome to the Flu-GLUE User Guide!

**Influenza viruses** are known for causing seasonal epidemics of respiratory disease worldwide. Their ongoing evolution presents a significant public health challenge due to the emergence of new strains capable of causing seasonal outbreaks or even pandemics.

Flu-GLUE is an open resource supporting the comparative genomic analysis of influenza viruses, developed using the **[GLUE](https://github.com/giffordlabcvr/gluetools)** software framework. This resource facilitates the study of **influenza A virus (IAV)**, **influenza B virus (IBV)**, **influenza C virus (ICV)**, and **influenza D virus (IDV)**, emphasizing collaborative research through decentralized data sharing.

## Key Features

-   **Comprehensive Database:** Flu-GLUE integrates influenza genome feature definitions, genome-length reference sequences, multiple sequence alignments, and standardized metadata for all major influenza lineages (IAV, IBV, ICV, IDV).

-   **GLUE Framework Integration:** Built on the GLUE software framework, Flu-GLUE offers an extensible platform for efficient, standardized, and reproducible genomic analysis of influenza viruses.

-   **Phylogenetic Structure:** Flu-GLUE organizes influenza virus sequence data in a phylogenetically structured manner, enabling easy exploration of evolutionary relationships among different virus strains.

-   **Rich Annotations:** Annotated reference sequences provide rigorous comparative genomic analysis capabilities related to conservation, viral adaptation, structural context, and genotype-to-phenotype associations.

-   **Automated Genotyping:** Flu-GLUE supports automated genotyping of influenza virus sequences (including subgenomic sequences) via GLUE's maximum likelihood clade assignment (MLCA) algorithm.

-   **Collaborative and Decentralized:** Flu-GLUE fosters direct collaboration between researchers, moving beyond the traditional hub-and-spoke model by promoting a decentralized system for data sharing and tool development.

-   **GenBank Filtering Tools Integration:** The inclusion of GenBank filtering tools enhances data quality and consistency, facilitating more accurate and reliable analyses.

-   **Extensible Resource:** The core Flu-GLUE project can be extended with additional layers, openly available via GitHub, enabling customized analyses and further project-specific developments.

## Decentralized Networks for Sharing Influenza Data and Analysis Tools

<img src="images/decentralised-blue.png" align="right" alt="" width="250"/>

Traditional approaches to influenza genome data analysis often rely on **centralized repositories**, which follow a **'hub-and-spoke' model**. While this model has many advantages, its downside is that it restricts collaboration, scalability, and the reproducibility of data analysis, as researchers and public health professionals tend to work in silos. This fragmentation can limit the sharing of resources and prevent researchers from fully benefiting from each other's work.

**Flu-GLUE** aims to addresses these issues by offering a **decentralized, customizable platform** that allows users to **build and share localized resources**.

By enabling collaboration within a **distributed network**, Flu-GLUE aims to foster  **user-driven communities** that develop shared computational tools and standards. This **decentralized governance model** promotes **direct interaction** between users, enabling shared tool development and data refinement, and facilitating a dynamic approach to addressing influenza research challenges.


## Getting Started

Flu-GLUE can be used in two ways: either **as-is** via a prebuilt database (recommended for most users), or as a **customizable development project** you can build and adapt locally.

### Option 1: Quick Start with Docker

The **simplest and fastest way** to get started is to use the Docker-based version of Flu-GLUE.

1.  **Install Docker** on your system (see [Docker Installation](Docker-Installation) for details).

2.  **Install the Flu-GLUE Docker project**, which includes a prebuilt core database and access to common tools like RAxML and MAFFT.

3.  **Launch an interactive GLUE session** from which you can explore the data and perform analyses such as genotyping, mutation profiling, and phylogenetic tree reconstruction.

See the **[Docker Installation](Docker-Installation)** and **[Usage Overview](Usage-Overview)** pages for full instructions.

* * * * *

### Option 2: Custom Project Development (Advanced)

If you're interested in building or extending the Flu-GLUE core project---for example, to integrate your own datasets or modify project logic---follow the native installation route:

1.  **Install GLUE** natively, including Java, MySQL, and other dependencies.

2.  **Clone the Flu-GLUE GitHub repository** and build the project locally.

3.  Optionally, install one of the curated **filtered isolate datasets** to populate your project with preprocessed influenza sequence data (see Filtered Isolate Databases).

This option is best suited for advanced users, project developers, or anyone seeking full customization.

* * * * *

🛠 Additional Resources
-----------------------

-   [Usage Overview](Usage-Overview): Key functionality and workflows in the core project.

-   Filtered Isolate Databases: Datasets curated for IAV, IBV, ICV, and IDV.

-   [Expanding the Dataset](Expansion-Background): Guide to adding new data, developing layers, and building your own custom workflows.


* * * * *