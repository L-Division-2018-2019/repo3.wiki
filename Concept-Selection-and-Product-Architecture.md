## Weights assigned to prioritized objectives
|Objectives|Weightage|
|----|----|
|Cleanliness|9|
|Portability|7|
|Use of Standard Parts|6|
|Storage Capacity|8|
|Power Consumption|5|

***


## PUGH Chart
|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----|-----|-----|-----|-----|-------|
|Cleanliness|9|-|+|-|Datum|
|Portability|7|+|+|0|Datum|
|Use of Standard Parts|6|-|+|0|Datum|
|Storage Capacity|8|0|0|0|Datum|
|Power Consumption|5|+|-|0|Datum|
|+ Score|--|12|22|0|0|0|
|- Score|---|15|5|9|0|0|
|**Total**||**-3**|**17**|**-9**|**0**|
 *** 

# Justification
### Design Idea 1:
|  Objective  | Score given | Justification|
|  ----   |   -----   |  ---   |
|Cleanliness|-9|  Datum collects more garbage compared to the conveyor belt of this design. |
|Portability|7|  As placement of the bin is on top of the robot hence minimizing the space occupied when compared to datum.|
|Use of Standard Parts|-6|  It has only conveyor belt, so less use of standard parts compared to datum. |
|Storage Capacity|0| As compared to datum it has same bin storage capacity.  |
|Power Consumption|5|   As datum has more parts power consumption is more in datum. |

***
 
### Design Idea 2:
|  Objective  | Score given | Justification|
|  ----   |   -----   |  ---   |
|Cleanliness|9| As Rotatory blades generate water current large amount of garbage comes towards the conveyor belt.  |
|Portability|7|  As bin is placed on top of the robot it minimizes the size of the robot.|
|Use of Standard Parts|6| Use of conveyor belt and 2 rotating blades to generate water current which drives in the garbage. |
|Storage Capacity|0| It has same bin storage capacity when compared to datum. |
|Power Consumption|-5|   As more parts are used power consumption is more. |
***

### Design Idea 3:
|  Objective  | Score given | Justification|
|  ----   |   -----   |  ---   |
|Cleanliness|-9| As dozer is used, cleaning mechanism is slower compared to datum. |
|Portability|0| In both cases bin is not placed out of the robot. |
|Use of Standard Parts|0| Area covered by standard parts is same in both cases. |
|Storage Capacity|0| It has same bin storage capacity when compared to datum.  |
|Power Consumption|0| As same number of standard parts are used power consumption is same.  |
***
### Design Idea 4:
|  Objective  | Score given | Justification|
|  ----   |   -----   |  ---   |
|Cleanliness|0| Datum |
|Portability|0| Datum  |
|Use of Standard Parts|0| Datum  |
|Storage Capacity|0|  Datum  |
|Power Consumption|0| Datum  |
***
## Design Selected (The best design):
_**As Design Idea 2 has got more score ,so we have considered it as our design prototype to continue our project.**_

![img_20190218_132317](https://user-images.githubusercontent.com/44291539/52944983-b9fd3180-3396-11e9-937b-1c827595428d.jpg)

***
## Clustering of sub-function and functions :

![capture 2](https://user-images.githubusercontent.com/44291539/52916883-c8057080-330a-11e9-993d-215f30bc681b.PNG)
***

## Identified list of subsystems:

|Sl. No  |  Sub Systems name|
|----|----|
|1| Locomotion|
|2|  collecting |
|3|   Transferring |
|4|Forewarning|

*** 

 1. ****_Sub System 1_****

|  ** |  Sub System 2 | Sub System 3 | Sub System 4|
|---| ----  | ----  | ---   |
|Energy interaction| 1 | 0 | 0  |
|Data interaction | 0 |  0|  1|
|Material interaction|0 | 0 | 0 |
|Spatial interaction|  0|  0|  0|

**Explanation:** Electricity flows from subsystem 1 to subsystem 2.
                 Data that is empty or full is transferred from subsystem 1 to subsystem 4.
*** 

 2.****_Sub system 2_****

| ** |  Sub System 1 | Sub System 3 | Sub System 4|
|---| ----  | ----  | ---   |
|Energy interaction| 1 |  1|  0 |
|Data interaction |  0| 0 | 1 |
|Material interaction|0 |  1| 1 |
|Spatial interaction|  0| 1 | 0 |

**Explanation:**  Electricity flows from subsystem 2 to subsystem 3.
                 Data that is empty or full is transferred from subsystem 2 to subsystem 3 and waste is transferred from    
                 collecting unit to relocating unit via conveyor belt.
***


3.****_Sub System 3_****

| **  |  Sub System 1 | Sub System 2 | Sub System 4|
|---| ----  | ----  | ---   |
|Energy interaction|0  |1  |0   |
|Data interaction | 0 | 0 |1  |
|Material interaction| 0|  1| 1 |
|Spatial interaction|  0| 1 | 0 |

**Explanation:** Electricity flows from subsystem 2 to subsystem 3.
                 Data that is empty or full is transferred from subsystem 2 to subsystem 3 and waste is transferred from    
                 collecting unit to relocating unit via conveyor belt.
***
4.****_Sub System 4_****

| **  |  Sub System 1 | Sub System 2 | Sub System 3|
|---| ----  | ----  | ---   |
|Energy interaction|0  | 0 | 0  |
|Data interaction | 1 | 1 | 1 |
|Material interaction|0 | 1 | 1 |
|Spatial interaction|  0| 0 | 0 |

**Explanation:** Data that is empty or full is transferred and waste is transferred.

***
## Functional tree v/s Components Hierarchy

![tempsnip1](https://user-images.githubusercontent.com/44291539/52944709-1449c280-3396-11e9-9bed-88610e6bcd1b.png)










