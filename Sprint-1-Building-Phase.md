# Sub System Name :->  _MOVEMENT_

## Fabrication Plan


### Rotating Blades


 **Things Required:-**

1)  PVC pipe 10 cm length , 50mm diameter

2) Aluminium blades 10 cm length , 3cm breadth

3) Nuts and bolts

4) Foam board 20mm thickness, 50mm diameter

**Process:-**

* Attach the foam board on either sides of the pvc pipe.

* On the surface of the pipe four aluminium blades were attached with a gap of 4 cm in between each of the blades.

* The blades were tightened using nuts and bolts.

* Either sides of the pipes were concealed using Teflon tape, holes were considering the center of the rotating blade.

* The blade is fixed to the motor shaft.

***

### Rudders


**Things Required:-**

1)  Foam sheet 16mm thickness ,20 cm length, 5 cm width.

**Process:-**

* Sanding was done to the foam sheet in order to give streamlined shape so that friction between the rudder and water is reduced.
* The rudder is attached to the shaft of servo motor.
 
## Subsystem Integration:-
  The base of the robot consists of two pvc pipe, in which motor is fixed to which the rotating blade's is connected .
  The fabricated parts are attached to it.

## System interaction
Electricity flows to the subsystem from the power supply, the movement of the robot is controlled with the help of the bluetooth module.
 
## Program

#include <Servo.h>

#define SERVO_PIN 8

Servo s;

int pos = 75;
 
* void setup() 
* {
*   s.attach(SERVO_PIN);
* }

* void loop() 
* {
*  else if(ch == '3')//SERVO RIGHT
*   {
*     Serial.println("Servo Moving Right");
*     for (pos = 75; pos >=35 ; pos -= 1) 
*     {
*       s.write(pos);
*       delay(15); 
*     }
*   }
*   else if(ch == '4')//SERVO RIGHT TO MIDDLE
*   {
*     Serial.println("Servo Moving from Right to Middle");
*     for (pos = 35; pos <=75 ; pos += 1) 
*     {
*       s.write(pos);
*       delay(15); 
*     }
*   }
*    else if(ch == '5')//SERVO LEFT
*   {
*     Serial.println("Servo Moving Left");
*     for (pos = 75; pos <=105 ; pos += 1) 
*     {
*       s.write(pos);
*       delay(15); 
*     }
*   }
*   else if(ch == '6')//SERVO LEFT TO MIDDLE
*   {
*     Serial.println("Servo Moving from Left to Middle");
*     for (pos = 105; pos >=75 ; pos -= 1) 
*     {
*       s.write(pos);
*       delay(15); 
*     }
*   }
* }


 























         




















































