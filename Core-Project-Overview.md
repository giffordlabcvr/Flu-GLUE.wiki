## Flu Core Project Overview

**Flu-GLUE** is designed to be useful across a range of technical and analytical contexts --- from individual researchers exploring data interactively, to institutional teams embedding Flu-GLUE into larger surveillance or diagnostic platforms. This page outlines three main levels of usage, providing a conceptual map of how the system can be applied.

* * * * *

Level 1: Interactive Use via the GLUE Command Layer
---------------------------------------------------

At this level, users interact directly with the Flu-GLUE database using GLUE's powerful **command-line interface (CLI)**. This mode is well-suited for:

-   **Browsing and querying** influenza virus sequence data

-   **Filtering** sequences and alignment members by metadata or genome coverage

-   **Performing genotyping** using Maximum Likelihood Clade Assignment (MLCA)

-   **Profiling mutations** in protein-coding regions

-   **Inspecting multiple sequence alignments** and reference annotations

-   **Exporting results** in standard formats

This mode emphasizes **transparency and exploratory analysis**, allowing researchers to craft precise queries and leverage the curated genomic context embedded within Flu-GLUE.

> To get started, launch an interactive session using either a native or Docker-based installation (see [Installation](https://github.com/giffordlabcvr/Flu-GLUE/wiki/Docker-Installation)).

* * * * *

Level 2: Custom Analysis and Automation via Scripting
-----------------------------------------------------

For users who want to go beyond interactive exploration, GLUE provides a **JavaScript-based scripting layer** that enables:

-   **Custom workflows**, such as batch classification, isolate filtering, or sequence selection

-   **Custom outputs**, including export of alignment slices, variant reports, and derived metadata

-   **Project extensions**, such as new fields, modules, or data processing logic tailored to specific research goals

-   **Automation**, allowing repeatable processing of new data sets

Scripts are often tied to **GLUE modules** via XML configuration, allowing parameters to be passed in from the command line or invoked via web services. These tools form the basis for building **bespoke analysis pipelines** within the Flu-GLUE environment.

> For examples, see `scripts/` and `modules/` directories within the Flu-GLUE repository.

* * * * *

Level 3: Integration into Broader Systems and Workflows
-------------------------------------------------------

At the highest level, Flu-GLUE can be deployed as part of a **larger platform or microservices architecture**, supporting operational, clinical, or public health applications.

Use cases at this level include:

-   **Automated surveillance pipelines**, continuously analyzing new influenza sequences

-   **Clinical support tools**, providing real-time resistance prediction or lineage assignment

-   **Web-based portals**, exposing Flu-GLUE functionality through graphical or programmatic interfaces

-   **Containerized deployments**, enabling scalable and portable solutions using Docker or orchestration tools

In this model, Flu-GLUE operates as a **modular engine**, exposed through standardized interfaces and interacting with other components such as databases, visualization platforms, and workflow managers.

> This architecture supports fully **reproducible and extensible pipelines**, with Flu-GLUE at the core of viral genomics workflows.

* * * * *

Summary
-------

| Level | Mode of Use | Primary Audience | Key Capabilities |
| --- | --- | --- | --- |
| 1\. Interactive Use | GLUE CLI | Researchers, analysts | Manual exploration, querying, genotyping, profiling |
| 2\. Custom Scripts | JavaScript + Modules | Bioinformaticians | Automation, extension, custom logic |
| 3\. System Integration | Services / Pipelines | Developers, public health teams | Infrastructure integration, scalable workflows |

* * * * *