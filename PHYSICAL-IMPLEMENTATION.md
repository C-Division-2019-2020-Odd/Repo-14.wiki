# SPRINT 1:

Our product first sprint is conveyor belt . which consist one DC motor with 30 RPM and we made belt with rubber tire.
and we also used nylon rods.
![](https://github.com/C-Division-2019-2020-Odd/Repo-14/blob/master/WhatsApp%20Image%202019-12-10%20at%208.58.08%20AM.jpeg)

# SPRINT 2:
Our sprint 2 is storage of caps in which we used stepper motor and foam sheet.
![](https://github.com/C-Division-2019-2020-Odd/Repo-14/blob/master/WhatsApp%20Image%202019-12-10%20at%208.58.07%20AM.jpeg)
# SPRINT 3:
Our sprint 3 is capping section.in which two DC motors are used. One for lifting another motor with screw mechanism  and other for fitting cap to bottle.
![](https://github.com/C-Division-2019-2020-Odd/Repo-14/blob/master/WhatsApp%20Image%202019-12-10%20at%208.58.08%20AM%20(1).jpeg)
Our product C programm:

#include <Stepper.h>
Stepper myStepper(512, 40, 41, 42, 43);

void setup() 
{
  Serial.begin(9600);
  pinMode(13,OUTPUT);
  pinMode(2,OUTPUT);
  pinMode(9,OUTPUT);
  pinMode(10,OUTPUT);
  pinMode(5,OUTPUT);
  pinMode(6,OUTPUT);
  myStepper.setSpeed(5);
}

void loop() 
  
{
 if(Serial.available())
 {
  char Serial_data=Serial.read();
  
  
  if(Serial_data=='q')
  {
   Serial.println(Serial_data);
   digitalWrite(9,HIGH);
   digitalWrite(10,LOW);
  }
  if(Serial_data=='w')
  {
   Serial.println(Serial_data);
   digitalWrite(9,LOW);
   digitalWrite(10,LOW);
  }
  if(Serial_data=='e')
  {
   Serial.println(Serial_data);
   digitalWrite(9,LOW);
   digitalWrite(10,HIGH);
  }
  if(Serial_data=='a')
  {
   Serial.println(Serial_data);
   digitalWrite(5,HIGH);
   digitalWrite(6,LOW);
  }
  if(Serial_data=='s')
  {
   Serial.println(Serial_data);
   digitalWrite(5,LOW);
   digitalWrite(6,LOW);
  }
  if(Serial_data=='d')
  {
   Serial.println(Serial_data);
   digitalWrite(5,LOW);
   digitalWrite(6,HIGH);
  }
    if(Serial_data=='z')//capper:
  {
   Serial.println(Serial_data);
   digitalWrite(13,HIGH); 
   digitalWrite(2,LOW);
  }
    if(Serial_data=='x')
  {
   Serial.println(Serial_data);
   digitalWrite(13,LOW);
   digitalWrite(2,LOW);
  }
    if(Serial_data=='c')
  {
   Serial.println(Serial_data);
   digitalWrite(13,LOW);
   digitalWrite(2,HIGH);
  }  
    if(Serial_data=='1')//stepper:
  {
   Serial.println(Serial_data);
   myStepper.step(455);
  
  }
}
}

