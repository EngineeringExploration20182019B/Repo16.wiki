Flowchart

![sprint 2](https://user-images.githubusercontent.com/42960935/49463234-f0a6bf80-f81d-11e8-9eaf-ffe40806caff.PNG)

Circuit Diagram

![circuit diagram 1](https://user-images.githubusercontent.com/42960935/49463436-614ddc00-f81e-11e8-8d39-af7873258aeb.PNG)

Test Plan

At the end of sprint 2 we had expected the the brush to dip into the container with the help of servo motor and control the bot using an android app constructed by MIT by using a Bluetooth module as a receiver in the bot.

Test Result

The brush was able to dip into the controller by making the servo motor rotate 90 degrees and we were able to control the bot using the android application made from MIT and the Bluetooth module was able to receive signals from the smartphone. 

Arduino Code

  #include <Servo.h>
Servo myservo;  // create servo object to control a servo
// twelve servo objects can be created on most boards

int pos = 0;    // variable to store the servo position

void setup() {
 Serial.begin(9600);
 myservo.attach(9);
 pinMode(13,OUTPUT);
 pinMode(5,OUTPUT);
 pinMode(6,OUTPUT);
 pinMode(10,OUTPUT);
 pinMode(11,OUTPUT);
 pinMode(12,OUTPUT);
 pinMode(13,OUTPUT);
    // attaches the servo on pin 9 to the servo object
}

void loop() {
  int data;
  data=Serial.read();
  
  if(data=='1')
  {
    digitalWrite(10,HIGH);
    digitalWrite(11,LOW);
    digitalWrite(12,HIGH);
    digitalWrite(13,LOW);
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    delay(1000);
    
    digitalWrite(5,HIGH);
    digitalWrite(6,LOW);
    delay(1000);
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    delay(1000);
    
    digitalWrite(5,HIGH);
    digitalWrite(6,LOW);
    delay(1000);
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    delay(1000);
    
    digitalWrite(5,HIGH);
    digitalWrite(6,LOW);
    delay(1000);
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    delay(1000);
    
    digitalWrite(5,HIGH);
    digitalWrite(6,LOW);
    delay(1000);
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    delay(1000);
    
    digitalWrite(5,HIGH);
    digitalWrite(6,LOW);
    delay(1000);
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    delay(1000);
    
    digitalWrite(5,HIGH);
    digitalWrite(6,LOW);
    delay(1000);
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    delay(1000);
    
    digitalWrite(5,HIGH);
    digitalWrite(6,LOW);
    delay(1000);
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    delay(1000);
    
    digitalWrite(5,HIGH);
    digitalWrite(6,LOW);
    delay(1000);
    digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    delay(1000);
    
   
    

    
    
   }
   if(data=='2')
  {
    digitalWrite(5,LOW);
    digitalWrite(6,LOW);
      digitalWrite(10,LOW);
    digitalWrite(11,LOW);
    digitalWrite(12,LOW);
    digitalWrite(13,LOW);
    
  }
  
  if(data=='3')
  {for (pos = 0; pos <= 90; pos += 1)  // goes from 0 degrees to 90 degrees
    // in steps of 1 degree
    myservo.write(pos);  
    delay(15);

    // tell servo to go to position in variable 'pos'
                        // waits 15ms for the servo to reach the position
  }
  else if(data=='4')
  {
  for (pos = 90; pos >= 0; pos -= 1)  // goes from 90 degrees to 0 degrees
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
      delay(15); 
           digitalWrite(5,LOW);
    digitalWrite(6,HIGH);
    delay(1000);
    
    digitalWrite(5,HIGH);
    digitalWrite(6,LOW);
    delay(1000);
      digitalWrite(5,LOW);
    digitalWrite(6,LOW);
      // waits 15ms for the servo to reach the position
  }
   if(data=='5')
  {
    digitalWrite(10,HIGH);
    digitalWrite(11,LOW);
    digitalWrite(12,HIGH);
    digitalWrite(13,LOW);
  }
  else if(data=='6')
  {
    digitalWrite(10,LOW);
    digitalWrite(11,LOW);
    digitalWrite(12,LOW);
    digitalWrite(13,LOW);
  }
  
}

