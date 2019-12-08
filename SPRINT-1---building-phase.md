#   subsystem 1 :
##  a.  Indicators
##  b. Fabrication plan
  material used are foam board, 2 red LED lights and 2 green LED lights
    In the foam sheet 4 holes are drilled and 2 green and 2 red LED's are attached.
then the led's are connected to bread board from which they works according to program. 
## c. interaction aspect details
   if start button is pressed then greed LED glows and when stop button is pressed red LED glows
again if duster is moving in forward direction green LED glows
and if duster is moving in backward direction red LED glows
## program
  void setup() {
  // put your setup code here, to run once:
  Serial.begin(9600);  
  pinMode(5,OUTPUT);
  pinMode(6,OUTPUT);
  }
  void loop() {
  // put your main code here, to run repeatedly:
  char data;
 data=Serial.read();
if(data=='1')
  {
    digitalWrite(6,LOW);//green light indicating motion
    digitalWrite(5,HIGH);//red light indicating non motion
 }
if(data=='2')
  {
    digitalWrite(6,LOW);//green light indicating motion
    digitalWrite(5,HIGH);//red light indicating non motion
  }
 if(data=='3')
  {
    digitalWrite(5,LOW);//red light indicating non motion
    digitalWrite(5,LOW);//red light indicating non motion
  }
}


## photo
![](https://github.com/B-division-2019-2020-odd/Repo-03/blob/master/IMG_20191125_120822.jpg?raw=true)
![](https://github.com/B-division-2019-2020-odd/Repo-03/blob/master/indicators.jpg?raw=true)
