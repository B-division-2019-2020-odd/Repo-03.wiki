## a) sub system name 
 Accuracy in cleaning
## b) fabrication plan
 the cleaning part is done by rack and penion mechanism
 teeth's are carved on either side.
 rack is made up of nylon rod and penion is of plastic.
 magnetic duster is attached to the rack at one side by nuts and bolts,
 acrylic sheets are used to cover the duster and vinyl paper is used to look better.
## c) Interaction aspect details
  by tapping a button the motor starts rotating either clockwise or anticlockwise based on the button tapped,
 hence the duster moves forward or backward.
## d) program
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
## e) Built subsystem image
 DUSTER
![](https://github.com/B-division-2019-2020-odd/Repo-03/blob/master/dusterrr.jpg?raw=true)
 MOTOR AND OTHER COMPONENTS
 ![](https://github.com/B-division-2019-2020-odd/Repo-03/blob/master/motarconstruct.jpg?raw=true)