# Creating Monolithic Ingestion Packages

An ingestion package for RACK that has all required contents in a single directory is what we refer to as a "monolithic" ingestion package in this wiki. Such a monolithic package can be created using RITE through the following steps:

**Step 1.** Go to `File > New > Project`

![step1](images/monolithic_ingestion/1.png)

**Step 2.** Select  `General > Project`

![step2](images/monolithic_ingestion/2.png)

**Step 3.** Give a name to your package and click on `Finish`

![step3](images/monolithic_ingestion/3.png)

**Step 4.** The newly created project is now shown in the Project Explorer view

![step4](images/monolithic_ingestion/4.png)

**Step 5.** You can now manually add sub-directories under the project or drag-and-drop them from other locations (see [here](Adding-Projects-and-Directories) for more information on importing/creating projects). The manifest and other `.yaml` files should be added as appropriate (learn more about Manifests [here](Manifests)).  

![step5](images/monolithic_ingestion/5.png)

**Step 6.** You can now [ingest your package into RACK](RACK-Ingestion).

### Go back to [Wiki Home](Home)

<hr>
Copyright (c) 2021-2023 General Electric Company, Galois, Inc.

All Rights Reserved

This material is based upon work supported by the Defense Advanced Research Projects Agency (DARPA) under Contract No. FA8750-20-C-0203.

Any opinions, findings and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the Defense Advanced Research Projects Agency (DARPA).

Distribution Statement "A" (Approved for Public Release, Distribution Unlimited)