# Assign weightage for the stated objectives


Objectives|Weightage
-|-
Accuracy|9
Speed|8
Portability|6
Aesthetics|4

# PUGH Chart

Objectives|Weightage|Design idea 1|Design idea 2|Design idea 3|Design idea 4
-|-|-|-|-|-
Accuracy|9|+1|+2|D|-1
Speed|8|-1|+1|D|-1
Portability|6|-1|-1|D|-1
Aesthetics|4|+1|+2|D|-1
+Score||13|34|0|0
-Score||-14|-6|0|-27
Total||-1|28|0|-27

**The best concept selected is design idea 2(drum feeder)**

**DESIGN IDEA NO**|**OBJECTIVES**|**SCORE GIVEN**|**JUSTIFICATION**
-|-|-|-
1|Accurate|+1|The machine is  accurate as compared to datum
 ||Speed|-1|Speed can be controlled
 ||portable|-1|The machine is not portable
 ||Asthetics|+1|The looks of the machine is comparatively  attractive
2|Accurate|+2|The machine is very accurate
 ||Speed|+1|Speed can be controlled and is high
 ||portable|-1|The machine is easily portable
 ||Asthetics|+2|The looks of the machine attractive and non clumsy 
3|Accurate|0|Datum
 ||Speed|0|Datum
 ||portable|0|Datum
 ||Asthetics|0|Datum
4|Accurate|-1|The machine is accurate
 ||Speed|-1|Speed can be controlled very accurately
 ||portable|-1|The machine is portable but is bit difficult
 ||Asthetics|-1|The looks of the machine is comparatively attractive



# Identified sub system list

Sl.No|Sub system name|
-|-
1|Individual feeding
2|Colour sensing
3|Size separation 
4|Indication

## Interaction Details

**Material Interaction** : Solids,Liquids and Gases that flow from one subsystem to next.

**Energy Interaction** : Energies that must be transmitted or shielded between sub systems.

**Data Interaction** : Signals(tactile,acoustics,electrical,visual,etc.)that must be processed from one sub system to the next.

**Spatial Interaction** : Geometrical dimensions,degrees of freedom,tolerances and constraints that must be maintained between the sub systems


### Sub system 1

||Sub system 2|Sub System 3|Sub system 4
-|-|-|-
Energy Interaction|1|0|1
Data Interaction|1|0|1
Material Interaction|1|1|1
Spatial Interaction|0|1|1 


### Sub system 2

||Sub system 1|Sub System 3|Sub system 4
-|-|-|-
Energy Interaction|1|0|1
Data Interaction|1|0|1
Material Interaction|1|1|1
Spatial Interaction|0|0|1


### Sub system 3

||Sub system 1|Sub System 2|Sub system 4
-|-|-|-
Energy Interaction|0|0|0
Data Interaction|0|0|0
Material Interaction|1|1|1
Spatial Interaction|0|0|0



### Sub system 4

||Sub system 1|Sub System 2|Sub system 3
-|-|-|-
Energy Interaction|1|1|1
Data Interaction|1|1|1
Material Interaction|0|0|0
Spatial Interaction|0|0|0

