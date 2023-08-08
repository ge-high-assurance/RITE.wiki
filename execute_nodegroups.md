# Execute Nodegroups Stored on RACK

RITE allows users to execute nodegroup[s stored in the RACK nodegroups store and display the results.]

**Step 1.** Before one can execute nodegroups, one must select a directoy as the RACK Project so that the resultant `.csv` files can be stored there. To do this, right click on a directory from the Project Explorer view and click on `Set as RACK Project`.
![en1](images/execute_ndgrp/1.png)

**Step 2.** Then, navigate to the `Nodegroup Info` tab and select the checkmark infront of the nodegroup to be executed. (**Note:** Multiple nodegroups can be checked at this stage, but only one nodegroup can be executed at a time.)

![en2](images/execute_ndgrp/2.png)

**Step 2.** Once the checkmark for a nodegroup has been selected, right click on the checked nodegroup and select `Query Nodegroup(s)`.

![en3](images/execute_ndgrp/3.png)

**Step 4.** In the pop up that appears, select the data graph to query and click on `Execute Query Nodegroup`.

![en4](images/execute_ndgrp/4.png)

**Step 5.** After execution, the results are shown in the `Query Results` tab. To view the raw `.csv` files generated, navigate to the newly-created `QueryResults` directory under the directory that was set as the RACK Project.  

![en5](images/execute_ndgrp/5.png)



### Go back to [Wiki Home](Home.md)

<hr>
Copyright (c) 2021-2023 General Electric Company, Galois, Inc.

All Rights Reserved

This material is based upon work supported by the Defense Advanced Research Projects Agency (DARPA) under Contract No. FA8750-20-C-0203.

Any opinions, findings and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the Defense Advanced Research Projects Agency (DARPA).

Distribution Statement "A" (Approved for Public Release, Distribution Unlimited)