Docker Installation for Flu-GLUE
================================

How Docker-Based GLUE Works
---------------------------

GLUE is packaged into two Docker images:

-   **[`cvrbioinformatics/gluetools-mysql`](https://hub.docker.com/repository/docker/cvrbioinformatics/gluetools-mysql/general)**: Provides the MySQL database backend for GLUE, including scripts to manage datasets. This container runs in the background and offers persistent data storage.

-   **[`cvrbioinformatics/gluetools`](https://hub.docker.com/repository/docker/cvrbioinformatics/gluetools/general)**: Contains the GLUE engine, supporting tools (e.g., MAFFT, RAxML), and an interactive shell for running GLUE commands.

* * * * *

Steps to Install Docker-Based Flu-GLUE
--------------------------------------

### 1\. Install Docker

Ensure Docker is installed on your system. Follow the instructions here:\
🔗 [Install Docker](https://docs.docker.com/get-docker/)

* * * * *

### 2\. Set Up the `gluetools-mysql` Container

Pull the database image:

```
docker pull cvrbioinformatics/gluetools-mysql:latest
```

Start a container running in the background:

```
docker run --detach --name gluetools-mysql cvrbioinformatics/gluetools-mysql:latest

```

> ℹ️ The `gluetools-mysql` container provides persistent storage for GLUE projects and runs as a daemon.

* * * * *

### 3\. Install the Flu-GLUE Project

Load the Flu-GLUE dataset into the running database container:

```
docker exec gluetools-mysql installGlueProject.sh flu_glue
```

This installs the latest Flu-GLUE database from GitHub:

```
https://github.com/giffordlabcvr/Flu-GLUE/raw/refs/heads/main/flu_glue.sql.gz
```

### 4\. Start a GLUE Shell Session

Pull the interactive shell image:



```

```




```

```





```

```

