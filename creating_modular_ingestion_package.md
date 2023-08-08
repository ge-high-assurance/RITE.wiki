# Creating Monolithic Ingestion Packages

RITE allows users to generate ingestion packages without needing to manually put all the necessary files in the same directory. We call such ingestion packages "modular". This can be achieved through the following steps:

**Step 1.** Start with an empty workspace

![step1](images/modular_ingestion/1.png)

**Step 2.** Add projects/directories to the workspace from different locations as desired (see [here](add_projects.md) for more information on importing/creating projects).

![step2](images/modular_ingestion/2.png)

**Step 3.** Choose a project/directory to add the manifest file to (learn more about Manifests [here](manifests.md)). A best practice is to use the project/directory that contains instance data.

![step3](images/modular_ingestion/3.png)

**Step 4.** One subtle difference between manifests in modular ingestion packages vs manifests in [monolithic ingestion packages](creating_monolithic_ingestion_package.md) is that the references to the configuration files must have either absolute or relative addresses since the projects/directories may not be in the same root location.

![step4](images/modular_ingestion/4.png)

**Step 5.** You can now [ingest your package into RACK](uploading_package.md).


### Go back to [Wiki Home](Home.md)

<hr>
Copyright (c) 2021-2023 General Electric Company, Galois, Inc.

All Rights Reserved

This material is based upon work supported by the Defense Advanced Research Projects Agency (DARPA) under Contract No. FA8750-20-C-0203.

Any opinions, findings and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the Defense Advanced Research Projects Agency (DARPA).

Distribution Statement "A" (Approved for Public Release, Distribution Unlimited)