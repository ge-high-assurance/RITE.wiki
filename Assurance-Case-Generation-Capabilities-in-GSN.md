# Tutorial for Using the Automatic GSN Inference Feature of the RITE

>__Note__ A video walkthrough accompanying this tutorial will be made available soon 

>__Note__ Ingestion package to be used for this tutorial:  [gsn_demo.zip](https://github.com/ge-high-assurance/RITE/files/11782930/gsn_demo.zip)


## The GSN Ontology


To allow instantiation of GSN elements in RACK, we have created a GSN CORE ontology in SADL that has the necessary semantics for encoding GSN elements. The GSN CORE is built upon the RACK CORE Ontology. 

![The GSN CORE Ontology](https://github.com/ge-high-assurance/RITE/assets/98990225/5999b7e0-feb9-488c-8311-f60cbec4f252)


The GSN CORE Ontology allows formalizing the verbiage of the GSN Community Standard V2. However, to make meaningful GSN fragments from RACK, it is necessary to be able to annotate project-specific RACK evidence artifacts with the GSN elements like goals, strategies, and contexts. The GSN PATTERN CORE ontology is a template that can be used to encode project-specific information as custom project-specific GSN patterns. These patterns can be used by the Automtic GSN Inference Engine to connect the project-specific RACK data to the GSN standard. 


### GSN PATTERN CORE for Connections
The connections patterns allow users to encode useful information to the GSN elements such as:
1. If a goal/strategy has been developed (i.e., completely supported by their children)
2. If a solution is supportive of its parent 
3. The context of a goal
4. The actual data item that defines a solution node

![GSN PATTTERN CONNNECTORS](https://github.com/ge-high-assurance/RITE/assets/98990225/6da8380d-53c6-4802-b851-e9fa49a3c78f)



### GSN PATTERN CORE for Annotations
The annotations patterns allow users to encode information regarding possible GSN structures in their project overlay such as:
1. If a strategy/goal instance is a pattern instance
2. The concerned goal class for a goal/strategy pattern
3. The concerned subgoal class for a strategy pattern
4. The property that connects the goal and the subgoal class in a strategy pattern
5. An evidence class in the project overlay and interpretation of its value for determining if the evidence is supportive or not

![GSN PATTERN ANNOTATIONS](https://github.com/ge-high-assurance/RITE/assets/98990225/82ae3cf2-71c8-4181-a454-c6e5f3ea90a2)

![image](https://github.com/ge-high-assurance/RITE/assets/98990225/2c59bd39-4b86-4f25-a09b-f42de109ab55)



## Creating Project-Specific Patterns using the GSN Ontology
Project-specific GSN patterns are basically some instances of the goal and strategy classes from the GSN CORE that can be created for any project overlay. These instances have useful project-specific information about hierarchical relationships between the different classes in the ontology that can lead to meaningful GSN fragments. These patterns are extracted by the Automatic GSN Inference Engine of RITE to use the data inside RACK for creating GSN fragments.

### Goal Patterns
These encode domain-specific claims for different classes and the information about all goal classes in the project overlay.

![SRI GOAL PATTERNS](https://github.com/ge-high-assurance/RITE/assets/98990225/ccce11ee-b278-4b1a-92f2-1aed73775c5a)


### Strategy Patterns
These encode information about goal-subgoal relationships between the classes in the ontology and the properties that connect them.

![SRI STRATEGY PATTERNS](https://github.com/ge-high-assurance/RITE/assets/98990225/24f74458-35a3-497f-a3e6-cea4e8b083bb)


### Evidence Patterns
These encode information about which classes in the ontology can be used as leaf level evidences and how to interpret their values as supportive/non-supportive.

![SRI EVIDENCE PATTERNS](https://github.com/ge-high-assurance/RITE/assets/98990225/7c6ffe1e-09c8-4e40-866d-ac8e993737f3)


### Path Inference From Patterns
The strategy patterns allow encoding information about domain-specific paths that can be used to instantiate the GSN fragments. For example the strategy patterns shown above contain infomation about the possible HAZARD --> TEST_STATUS path from the GE Ontology given below.

![GE PATH](https://github.com/ge-high-assurance/RITE/assets/98990225/39b258f8-deac-4edb-8e84-7acc1c3e2b98)



>__Warning__ 
>
>#### Known limitations:
>
>__Overlays:__
>
>1. Only supports overlays in which there is a maximum of 1 layer of nested classes. E.g. -- `ClassB is a type of ClassA` is allowed, but `ClassC is a type of ClassB /\ ClassB is a type of ClassA` is not allowed UNLESS `ClassA = THING \/ ENTITY`.
>2. A subclass cannot have a property with the same name as a property of the superclass. E.g. -- `ClassB is a type of Class A /\ propX describes ClassA with values of type ___` is allowed but `ClassB is a type of Class A /\ propX describes ClassA with values of type ___ /\ propX describes ClassB with values of type ___` is not allowed.
>
>__Paths:__
>
>Currently our Inference Engine only supports paths in which there is: 
>1. A partial order between the classes
>2. Only one possible linear path from each class
>
>The image below depicts a supported and an unsupported path tree. 
![Path Trees](https://github.com/ge-high-assurance/RITE/assets/98990225/ae057c7c-d1c0-490e-8ab1-e9934f127a6b)



## Using the RITE to Automatically Generate GSN Fragments
RITE can be used to automatically generate GSN fragments from the data inside RACK.

### Steps:
1. Create well-formed project pattterns
2. Ingest the RACK ontology, the GSN ontology, the project ontology, the patterns, and the instance data into RACK
3. Launch the RITE and do the following
    
    a. Click on `Window` and select `Preferences`. Specify the project pattern and ontology files and click on `Apply and Close`

![](https://github.com/ge-high-assurance/RITE/assets/98990225/640535a2-61b5-4664-b898-522e0b1e077d)

    b. Click on `RACK` and select `Automatic GSN Inference`
        
![](https://github.com/ge-high-assurance/RITE/assets/98990225/a9a81fc7-1bf5-4974-b866-66abd390d7d7)

    
    c. A window will open with a GUI to generate GSN fragments
           
 ![](https://github.com/ge-high-assurance/RITE/assets/98990225/4e99725a-9539-47f2-bd3f-1aa569416ea7)
 

    d. Clicking on `Get Possible Goals` will make the GUI query RACK and fetch all possible goals from the data as informed by the already ingested patterns.
          
![](https://github.com/ge-high-assurance/RITE/assets/98990225/99fef6f9-8712-4e01-824a-b01a8a9baea6)

    e. To generate GSN fragments for a goal, select a goal and click on `Generate Artifacts`. The GSN Inference Engine will then generate the SADL and SVG GSN artifacts for the selected goal.
         
![](https://github.com/ge-high-assurance/RITE/assets/98990225/ce5896b2-a164-4e22-9ca9-880f9b09a062)


    f. To enable easy visualization of complex GSN fragments, the GUI provides a button called `Navigate GSN`. After the artifacts have been created for the selected goal, the button will be activated and clicking on this button will take the users to a new window where the GSN can be traversed in a compact manner.
        
![](https://github.com/ge-high-assurance/RITE/assets/98990225/e2498990-9aed-4de6-9437-2e025ab0b403)
![](https://github.com/ge-high-assurance/RITE/assets/98990225/61f397ed-6f82-429a-ac85-cb06d775db15)


    

