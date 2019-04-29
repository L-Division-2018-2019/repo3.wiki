# Sub system name:- Indication
## Fabrication plan
### Bin


Things required:-

1)Foam sheet 8 mm  thickness with dimensions 25 cm width , 10 cm length  and height 8 cm.

Process:-

Take all the five foam sheet parts and glue it together to give a cuboid shape.

### System integration

To the bin fix two IR sensors adjacent to each other  on rear end , when both the IR values are high a buzzer will start beeping indicating the bin is full.

### System interaction

   Data that is empty or full is transferred and waste is transferred.

### Program
else if(state == 1)//IR DETECTS

  {

    Serial.println("Obstacle Present");

    digitalWrite(IR_DETECT, HIGH);

    digitalWrite(IR_PIN, HIGH);

   

  }

  else if(state == 0)//IR DOESN'T DETECT

  {

    Serial.println("No Obstacle");

    digitalWrite(IR_DETECT, LOW);

    digitalWrite(IR_PIN, LOW);

  }

  int IR1=digitalRead(IR_PIN);

  int IR2=digitalRead(IR_DETECT);

   if(IR2 == LOW && IR1 == LOW)

{

  Serial.println("Detected");

    tone(buzzer, 1000); // Send 1KHz sound signal...

    delay(1000);        // ...for 1 sec

    noTone(buzzer);     // Stop sound...

    delay(1000);        // ...for 1sec

}