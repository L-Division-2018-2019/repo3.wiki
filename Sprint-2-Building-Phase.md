# Subsystem 2- Transferring
## Fabrication plan
### Cylindrical Pulley
Things Required:

1) Nylon Pipe 20 mm diameter, 20 cm length

2) Aluminium Rod 10 mm diameter, 20 cm length

Process:-

Drill a see-through hole in nylon pipe of diameter same of aluminium rod. Push the rod inside the hole.
### Conveyor frame
**Things required:**
1) Foam sheet of 4 mm thickness and 40  cm length  and 20 cm width.

### System integration

  The frame of the conveyor belt is made by fixing the pulleys on either side ,the pulleys are encircled by an endless belt.
 ### System interaction

Electricity flows from subsystem 2 to subsystem 3.

Data that is empty or full is transferred from subsystem 2 to subsystem 3 and waste is transferred from
collecting unit to relocating unit via conveyor belt.

### Programs
 else if(ch == '7')//CONVEYOR START

  {

    Serial.println("Moving Conveyor");

    digitalWrite(DC_MOTOR_CONVEYOR_PIN_1,HIGH);

    /*digitalWrite(DC_MOTOR_CONVEYOR_PIN_2,LOW);*/

  }

  else if(ch == '8')//CONVEYOR STOP

  {

    Serial.println("Conveyor Stop");

    digitalWrite(DC_MOTOR_CONVEYOR_PIN_1,LOW);

   /* digitalWrite(DC_MOTOR_CONVEYOR_PIN_2,LOW);*/

  }

