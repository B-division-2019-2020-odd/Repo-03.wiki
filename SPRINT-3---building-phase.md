## a)Subsystem name
 Bluetooth app
## b)Fabrication plan
an app is created using MIT pp inventor
through which user gives commands.
## c)Interaction aspect details
after scanning 
there are 4 buttons namely
  1. clean board
  2. clean forward
  3. clean backward
  4. stop

if 1st button is pressed duster moves to and fro based on the delay given (12 sec) for 3 feet wide board and motor of 60 rpm red and green LED's glow accordingly.
if 2nd button is pressed duster moves forward and green led glows.
if 3rd button is pressed duster moves backward and green led glows.
if 4th button is pressed duster stops.
## d)program
 void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);
  pinMode(5,OUTPUT);
  pinMode(6,OUTPUT);
  pinMode(7,OUTPUT);
  pinMode(8,OUTPUT);
  }

void loop() {
  // put your main code here, to run repeatedly:
  char data;
 data=Serial.read();
  if(data=='0')
  {
    digitalWrite(6,LOW);//green light
    digitalWrite(5,HIGH);//red light
    digitalWrite(7,HIGH);//motor starts in forward direction
    digitalWrite(8,LOW);
    delay(10000);
    digitalWrite(7,HIGH);
    digitalWrite(8,HIGH);
    digitalWrite(5,LOW);//red light
    digitalWrite(6,HIGH);
    delay(3000);
    digitalWrite(7,LOW);//motor starts in backward direction
    digitalWrite(8,HIGH);
    digitalWrite(6,LOW);//green light
    digitalWrite(5,HIGH);//red light
    delay(10000);
    digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(5,LOW);//red light
    digitalWrite(6,HIGH);
    delay(2000);
    digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(5,LOW);//red light
    digitalWrite(6,LOW);
    delay(2000);
    //exit (0);
  }
  if(data=='1')
  {
    digitalWrite(6,LOW);//green light
    digitalWrite(5,HIGH);//red light
    digitalWrite(7,HIGH);//motor starts in forward direction
    digitalWrite(8,LOW);
  }
  if(data=='2')
  {
    digitalWrite(7,LOW);//motor starts in backward direction
    digitalWrite(8,HIGH);
    digitalWrite(6,LOW);//green light
    digitalWrite(5,HIGH);//red light
  }
  if(data=='3')
  {
    digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(5,LOW);//red light
    digitalWrite(6,HIGH);
    digitalWrite(7,LOW);
    digitalWrite(8,LOW);
    digitalWrite(5,LOW);//red light
    digitalWrite(6,HIGH);
  }
}
## e) Built sub system image
![](https://github.com/B-division-2019-2020-odd/Repo-03/blob/master/mit%20app.jpg?raw=true)
 









 