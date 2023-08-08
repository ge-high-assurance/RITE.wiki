# Creating Instance Data for Testing the Ontology on RACK

Using RITE, users can quickly create instance data corresponding to the ontology currently present in the running RACK instance.

**Note:** This tutorial assumes that the `RACK Project` directory has already been set ([see here](execute_nodegroups.md)). 

**Step 1.** Bring up the `Ontology Info` tab and expand a namespace to see the classes in that namespace.

![cid1](images/create_data/1.png)

**Step 2.** Right-click on a class of your choice and click on `Create Instance Data`.

![cid1](images/create_data/2.png)

**Step 3.** Step 2 will bring up a new tab with two sections. 

The first section shows the properties associated with the class, that users can choose to select or deselect, depending on their choice. Selecting a property implies that the users wish to associate entities, to the instances that they are creating, using the property.

The second section contains a table where each row represents a new instance of the class and each column represents each of the selected properties in the template.

![cid1](images/create_data/3.png)

**Step 4.** Fill in the table as desrired to create instances of the class, and then right click on the filed row. This will bring up a context menu that will have options for deleting the row, ingseting it into RACK, saving as a CSV file, or autopopulating next 10 rows.

![cid1](images/create_data/4.png)

**Step 5.** If the users choose to save the data as CSV, then a CSV file corresponding to the class is created in the location set as `RACK Project`. A correspinding `.yaml` file is also automatically ceated that can be later added to the manifest.

![cid1](images/create_data/5.png)

**Step 6.** If the users choose to autopopulate next 10 rows, then 10 rows at the end of the CSV table are autopopulated by using values from the selected row. Empty cells are copied as is. Non-empty cells have a random number attached as a suffix starting from the first row that is appended to the end of the CSV table. The same random number is incremented by 1 and added as suffix to the next row's non-empty cells and the process repeats upto 10 rows.

![cid1](images/create_data/7.png)


### Go back to [Wiki Home](Home.md)

<hr>
Copyright (c) 2021-2023 General Electric Company, Galois, Inc.

All Rights Reserved

This material is based upon work supported by the Defense Advanced Research Projects Agency (DARPA) under Contract No. FA8750-20-C-0203.

Any opinions, findings and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the Defense Advanced Research Projects Agency (DARPA).

Distribution Statement "A" (Approved for Public Release, Distribution Unlimited)