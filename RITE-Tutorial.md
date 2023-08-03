![rite_logo](https://user-images.githubusercontent.com/66636651/223227669-b9ce7bf7-ae01-4974-9e29-2c3ceb0c64b6.png)

# Getting Started with RITE 

This tutorial will give a brief overview of how to get started with RITE, connect it to RACK, and use some basic features.

## Prerequisites:
1. This tutorial assumes that users have the latest version of RACK already running in a docker container or VM. 
2. Users must ensure that they have JAVA 17 installed for Release [v0.6.0](https://github.com/ge-high-assurance/RITE/releases/tag/v0.6.0) and JAVA 11 for Release [v0.5.0](https://github.com/ge-high-assurance/RITE/releases/tag/v0.5.0) (other JAVA versions have not been tested and may not be compatible).

# Installing and Launching RITE

## Windows

For windows users, RITE is packaged as a compressed file. 

To run RITE, just unzip the corresponding compressed file from the latest release ([v0.6.0](https://github.com/ge-high-assurance/RITE/releases/tag/v0.6.0)). The resulting directory should look as the image below:

![wp1](https://user-images.githubusercontent.com/66636651/223227565-15e238c8-467a-4c1e-99f9-515b2af3f70a.png)

Users can then just click on the `RITE` icon to launch RITE.

## MacOS

For Mac users, to run RITE, unzip the corresponding compressed file from the latest release and sanitize the application by running the following command on terminal.
Change directory to the parent folder of the unzip application RITE.app. Execute the following command.
```
$ sudo xattr -rd com.apple.quarantine RITE.app/
```
Users can then just click on the `RITE.app` icon to launch RITE.
# Basic Functionalities Supported by v0.5.0

## 1. Setting RITE Preferences

RITE connects to RACK in the background using the SemTK Java API. Users can set connection preferences by using the `Preferences` menu in RITE. 

To access the RITE `Preferences` menu, click `Window` and select `Preferences`.

![sp1](https://user-images.githubusercontent.com/98990225/223202301-4a2bd552-4fc4-4581-9f40-06cb3ee4f32c.png)


In the next screen, users can set the desired connection parameters and click on `Apply and Close` to save their selections.

![sp2](https://user-images.githubusercontent.com/98990225/223201830-3c2e6869-434a-414a-8cd4-ea9b3ada996a.png)


Note: In the rest of this tutorial, just to show how the features work, we have created an `instanceData` directory in our sample ingestion package and set this directory as the `RACK Project`.

## 2. Creating a Manifest-Based Ingestion Package for RACK
 
RITE allows users to create manifest-based ingestion packages for RACK using a single end-to-end GUI.

To start a fresh ingestion package project, click on `Create a project` in the Package Explorer pane.

![cip1](https://user-images.githubusercontent.com/98990225/223203261-8edc8ff1-74ea-43b9-950b-7f9863a8aac0.png)


In the next screen, expand the `General` tab and select `Project`.

![cip2](https://user-images.githubusercontent.com/98990225/223203576-00236d7d-deb4-4162-a758-09fb2b1bb80d.png)


In the screen that follows, give a name to your project and click on `Finish`. 

For this tutorial, we will create a sample project called `sample-ingestion-package`.

![cip3](https://user-images.githubusercontent.com/98990225/223203993-589bbf84-5932-4d19-adfa-51e87e62b181.png)


![cip4](https://user-images.githubusercontent.com/98990225/223204454-195d54b2-3df3-445c-aaf8-c19607a219f9.png)


The new project will now be shown in the Project Explorer pane.

![cip5](https://user-images.githubusercontent.com/98990225/223204899-eda26690-a4d0-4b01-b4ff-15d3164344a0.png)


Now, users can populate their ingestion package by dragging and dropping files and folders or by manually creating the desired content. To learn more about how to create ingestion packages, refer to the [RACK ingestion package tutorial](https://github.com/ge-high-assurance/RACK/wiki/05-Preparing-Your-Own-Data).

One important feature that RITE allows is the ability to create and/or edit .yaml files directly in the GUI as shown below. 

![cip6](https://user-images.githubusercontent.com/98990225/223205421-4beb75b1-0bb3-4e1a-92f0-7350c7f6cb1d.png)


## 3. Ingesting a Well-Formed Ingestion Package into RACK

There are two ways to ingest a well-formed ingestion package into RACK. One is by directly ingesting via RITE and the other way is to compress the ingestion package into a .zip file and use the other RACK tools to ingest.

### 3.1 Ingest Using Manifest

Before directly ingesting a package into RACK from RITE, users can choose to delete all content on RACK by using the `Clear RACK` button. 

![ium1](https://user-images.githubusercontent.com/98990225/223207175-dd9261d1-735c-48a9-addb-e730cbc5baa5.png)



To ingest a package from RITE into RACK, users can right click on the manifest.yaml file in their ingestion package and click on `Ingest via Manifest File` in the context menu that appears.

![ium2](https://user-images.githubusercontent.com/98990225/223206167-e84afb8a-aab2-4fe6-8aa5-20076f1684e8.png)


### 3.2 Create and Ingest a .zip File

RITE allows users to compress a folder structure containing an ingestion manifest file and to upload the compressed zip file directly to RACK, shown in the context menu option below. NOTE: Contents on RACK are cleared before uploading the zip file, similar to the RACK UI

![image](https://user-images.githubusercontent.com/98990225/223426830-f863f4fa-6b85-43f4-a43f-97e8a1af13e2.png)


This feature essentially performs the same function as RACK UI ingestion using a compressed ingestion package. Additionally, the zip file is placed at the directory in which the top-level folder is situated in the filesystem. 

![image](https://user-images.githubusercontent.com/98990225/223427306-ebfb8358-1dfb-44f4-ae1a-313fb2ca3186.png)

## 4. Viewing Information about the Ontology and Nodegroups Stored on RACK
RITE allows users to view details about the ontology and nodegroups currently present in the RACK instance they are running in the background.

To view the ontology and nodegroup information, click on the green "refresh" icon in the toolbar.

![voi1](https://user-images.githubusercontent.com/98990225/223208017-8bb23d36-99cb-4ee6-a45c-4b37468e7423.png)


This will bring up two new tabs called `Ontology Info` and `Nodegroups`.

The `Ontology Info` tab will contain details about the domains and classes that are loaded in the running RACK instance. They can be expanded to see further details.

![voi2](https://user-images.githubusercontent.com/66636651/223222442-1711c4d3-f90f-42d2-8b7a-d1ef61e0aa4d.png)

The `Nodegroups` tab will show all the nodegroups that are curently present in the nodegroups store of the running RACK instance.

![voi3](https://user-images.githubusercontent.com/66636651/223222523-ae862ca9-9a78-4004-bb70-9e3ba9b4f013.png)



## 5. Quickly Creating Instance Data for the Ontology Currently Loaded on RACK
Using RITE, users can quickly create instance data corresponding to the ontology currently present in the running RACK instance.

To create instance data for a class, bring up the `Ontology Info` tab and expand a domain to see the classes in that domain.

Here, we have expanded the AGENTS domain to bring up the classes. 


![cid1](https://user-images.githubusercontent.com/66636651/223223066-3ecbe46f-6b38-45a3-bd2e-2fea2db20df2.png)

Users can then right-click on a class of their choice and click on `Create Instance Data`.

![cid2](https://user-images.githubusercontent.com/66636651/223223305-f73031f1-9cc5-4818-a721-cd6772c41ac1.png)

This will bring up a new tab with two sections. The first section shows the properties associated with the class, that users can choose to select or deselect, depending on their choice. Selecting a property implies that the users wish to associate entities, to the instances that they are creating, using the property.

The second section contains a table where each row represents a new instance of the class and each column represents each of the selected properties in the template.

![cid3](https://user-images.githubusercontent.com/66636651/223223992-f0e4489a-a629-4d03-808e-43f0b4738c32.png)

Users can now fill in the table as per their choice to create instances of the class.

After creating instances, users can select them using the checkboxes and choose to either upload them to RACK directly or save them as CSV files.

![cid4](https://user-images.githubusercontent.com/66636651/223224183-2bdf20b8-6e0d-46a7-abf2-f657fadd10a4.png)

If users choose to save the instances as CSV files, then a CSV file corresponding to the class is created in the location set as `RACK Project` in the RACK preferences page. A corresponding .yaml file is also automatically created that can be later added to the manifest.

For this example, we chose to save some dummy instance data as CSV files, which created a .csv and a .yaml file in the `instanceData` directory (in case these files do not automatically show up, users can right click on the directory in the Package Explorer and select `Refresh` from the context menu).  

![cid5](https://user-images.githubusercontent.com/66636651/223224411-84e65d2e-5b4a-4f64-99df-449a8ef6376f.png)

An additional feature that RITE provides to users is to "Autopopulate" 10 rows at the end of the CSV table by using values from the selected row. Empty cells are copied as is. Non-empty cells have a random number attached as a suffix starting from the first row that is appended to the end of the CSV table. The same random number is incremented by 1 and added as suffix to the next row's non-empty cells and the process repeats upto 10 rows. An example is given below, with the first image representing issue of command "Autopopulate ten rows", after selecting the first row in the CSV table. 

![image](https://user-images.githubusercontent.com/98990225/223429565-28d5cb3b-986a-4e87-a66c-6220b945e9c5.png)

After clicking autopopulate menu: 

![image](https://user-images.githubusercontent.com/98990225/223431382-cedbd027-ebf5-4753-964b-796ceee9f114.png)


Note: The autopopulate feature does not take into account the type of the CSV entries when creating 10 rows. It simply treats every cell as a string and concatenates a random number to its end. 
 

## 6. Executing Nodegroups Currently Loaded on RACK and Viewing Results

Apart from creating instance data on the fly, RITE also provides a functionality that users can use to run a nodegroup that's in the nodegroup store. 

To do this, users can bring up the `Nodegroups` tab, select a nodegroup, right-click on it, and then select the `Query Nodegroup` option. 

![qn1](https://user-images.githubusercontent.com/66636651/223226624-992cf72c-ad8e-45a3-ad37-b6550fbd50d1.png)

This will create a `Query Results` directory in the location set as `RACK Project` in the RACK Preferences page and save the results in a CSV file in that directory.
It will also open up a new `Query Results` view where the query results are shown in a tabular format.

![qn2](https://user-images.githubusercontent.com/66636651/223226831-7b81ce20-0012-455f-b2f4-a56f1c624cba.png)



## 7. Generating Ingestion Nodegroups for the Ontology Currently Loaded on RACK

RITE allows users to create generic ingestion nodegroups for the ontology currently loaded on the running RACK instance. 

To generate ingestion nodegroups for the ontology currently loaded on the running RACK instance, users can click on the RACK button and select the `Generate AA Ingestion Nodegroups` option.

![gin1](https://user-images.githubusercontent.com/66636651/223225110-685319f8-b4c8-4169-8d05-8b7cae4652d0.png)

This will create a new directory called `nodegroups` in the location set as `RACK Project` on the RACK Preferences page and ingestion nodegroups corresponding to the ontology will be saved as .json files in the newly-created `nodegroups` directory.

![gin2](https://user-images.githubusercontent.com/66636651/223226161-994ac937-c3cb-4b28-b456-80eefbad916a.png)

Note: User can also have a separate directory called `nodegroups` in another location of their ingestion package, as shown in our example ingestion package, where they can store their custom nodegroups and corresponding .yaml files.

## 8. SADL Model Development in RITE

RITE is integrated with the SADL plugin, which allows users to create and manage SADL files, just as they would do with the SADL IDE. 

![smd1](https://user-images.githubusercontent.com/66636651/223227234-9582f4a8-c74f-4847-b530-c56c1515dc89.png)

Clicking on `Project` and selecting `Build Project` automatically creates the Owl files for the SADL instances and data models.

![smd2](https://user-images.githubusercontent.com/66636651/223227412-df3e4d83-362d-434a-b5c7-313a83f0a361.png)

## 9. Integration with OSATE
Currently, the RITE tool can be used together with the OSATE plugin. RITE is compatible with OSATE version [2.10.2](https://osate-build.sei.cmu.edu/download/osate/stable/2.10.2/). 


### **Note**: This wiki is constantly evolving and will be periodically updated to reflect the latest state of the RITE tool. 

<hr>
Copyright (c) 2021-2023 General Electric Company, Galois, Inc.

All Rights Reserved

This material is based upon work supported by the Defense Advanced Research Projects Agency (DARPA) under Contract No. FA8750-20-C-0203.

Any opinions, findings and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the Defense Advanced Research Projects Agency (DARPA).

Distribution Statement "A" (Approved for Public Release, Distribution Unlimited)
