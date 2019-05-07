SLIDING FUNCTION plays a major role in the functioning of bot as it helps presser in changing the position to different keys where it has to press according to the tunes code embedded in the arduino.
        
# SUBSYSTEM NAME : SLIDER AND PRESSER

## PROGRAM :                    

void setup()

{

Serial.begin(9600);

pinMode(ledPin, OUTPUT); // declare the ledPin as an OUTPUT

servo1.attach(9);

delay(10);

servo1.write(110); // put finger at starting position

servo3.attach(10);

delay(10);

servo3.write(71); // position slider at starting position

//delay(5000); // wait 5 seconds before beginning

}

void playKey(int slidePos)

{

servo3.write(slidePos); // move slider servo to key position

delay(300); // give slider time to get there

servo1.write(85); // move finger down and press key

delay(100); //give time to move finger down

servo1.write(110); //pick finger back up

delay(300); //give time to pick finger up before next slider move

}

## SPRINT 1 IMAGE:

PRESSER-

![](https://user-images.githubusercontent.com/46952818/57319059-596dcd00-7119-11e9-9ecf-00982bf1aaca.jpeg)

SLIDER-
 
![](https://user-images.githubusercontent.com/46952818/57319681-c897f100-711a-11e9-9cff-47fb9d2aa275.jpeg)                                                                                                                                                                                                                                                                                                                                                      