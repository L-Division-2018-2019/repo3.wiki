* ##     _Need Statement_       :   "Beach Cleaner bot"


* ###   ___Designers___         :  _Raksha , Rohan , Sampreetha   ,   Saumyajit_


* ### _Clients_                 : Deepa ma'am , Neha ma'am , Kaushik sir , Sushma ma'am  

* ### _User_                    : Public

                                         
                                        TABLE.1:CASE STUDY
  |  Question   |   Answer   |   Category   |
  |   ---------    |  ---------  |  ---------  |
  | How will the robot be used ? | To keep our beaches clean and healthy. |Objective |  
  |Where robot is supposed to work(land or water)? | It should be working on water.|Objective|
  |Does the robot require usage of standard parts(Yes or No)? | Yes, standard parts like conveyor belt is used.|Objective|
  |Do you want the robot to be portable? |Yes,it should be portable | Objective|
  |What is the expected size of the robot? |the size of the robot should be similar to the average size of an  inverter | Constraint |
  |How long will the power of robot last?| It should work for at least 3 hours.| Constraint|
  |How much load of garbage will the robot be able to hold?| Capacity of bin should be of 3 kg.|Constraint|
  |How much can it cost ? | It should be around 4000 to 10000 rupees. | Constraint |
  |What function are expected from the robot?|It should detect ,pick and store the garbage. |Function|
  |Do you need any indication when the load capacity of the robot is full? | It should give a continuous beep sound.|Function|
  |Should the machine give any notifications for detecting & picking ?| It should notify on detection,picking and storing the garbage.|Function|
  |Do you want the robot to differentiate between the different kinds of garbage?|If it is possible, it should detect plastics, paper and dry leaves.|Function|
  |What is the mechanism you want for transferring the garbage to the garbage carrier?|It should have a belt like structure for transferring the garbage.| Function| 

## 1.1 Client's objectives :

   |   Sl.No.   |   Objective   |
   |--|---|
   |1|To keep our beaches clean and healthy|
|2|It should be  working on water|
|3| It should be portable|
|4| Efficient storage capacity|

  

## Pair-Wise Comparison chart



                                      TABLE.2:DESIGN OBJECTIVES

|  Goals  |  Cleanliness |  Portable  |  Eco friendly  |  Use of standard parts  |  Score  |
|  --------   |  ---------  |  --------- |  ---------  |  --------   |    ---------    |
|Cleanliness|****|1|1|1|3|
|Portable|0|****|1|0|1|
|Use of standard parts|0|0|****|0|0|
|Storage Capacity(bin)|0|1|1|****|2|


### Goals in order of decreasing value of importance:
1.  Cleanliness
2.  Storage capacity
3.  Portable 
4.  Use of standard parts


## Problem definition Version 1.1
**Design a Beach cleaning robot which uses a belt like structure for transferring garbage .The machine should cost between  4000-10000 rupees and should also be amphibious i.e working on land as well as water.**


## 1.2 Constraints
|   Sl. No.  |   Constraints   |
| ----  |  ----- |
 |1| Size of the robot(80x30x50 cm)|
 |2|Capacity of the garbage carriage (3 kg) because of buoyancy|
 |3| Operating time of the robot (3 hours)|


## Problem definition Version 1.2
**"Design a beach cleaning robot which uses a conveyor belt for transferring garbage.The machine should cost between  4000-10000 rupees and should also be amphibious i.e working on land as well as water.The machine should be of size 80x30x50cm. The capacity of the garbage carrier should be 3kg. The battery should be capable to operate for at least 4 hours at one stretch ."**

## 1.3 Functions
|   Sl. No.  |   Functions   |
| ----  |  ----- | 
|1|Detecting garbage |
|2|Picking garbage|
|3|Notifying on detection, picking |
|4|Giving indication if garbage bin is filled.|
|5|Traversing the given distance of at least 25m.|


## Problem definition Version 1.3
**"Design a Beach cleaning robot which uses a conveyor belt for transferring garbage.The machine should cost between 4000-10000 rupees and should also be amphibious i.e working on land as well as water.The machine should be of size 80x30x50cm. The capacity of the garbage carrier should be 3kg. The battery should be capable to operate for at least 4 hours at one stretch .The machine should be able to pick garbage. The machine should notify detection,Picking-up and storage of garbage and should also indicate when the storage bin is full. The machine should at least traverse a distance of 25m."**






