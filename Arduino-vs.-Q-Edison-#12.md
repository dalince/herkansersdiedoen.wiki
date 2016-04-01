`<iframe width="560" height="315" src="https://www.youtube.com/embed/kHC8KRdhE24" frameborder="0" allowfullscreen></iframe>`

De code die we hiervoor gebruikte:

int switchState = 0;
int loopklaar = 0;

void setup() {
  // put your setup code here, to run once:
pinMode(3,OUTPUT);
pinMode(4,OUTPUT);
pinMode(5,OUTPUT);
pinMode(2,INPUT);

}

void loop() {
  // put your main code here, to run repeatedly:
switchState = digitalRead (2);

if(switchState == LOW){
  //button is not pressed
  digitalWrite(3,LOW); // green led
  digitalWrite(4,LOW); // blue led
  digitalWrite(5,LOW); // yellow led
  
  loopklaar = LOW;
}
else {
  if (loopklaar == LOW){
  //when button is pressed
   digitalWrite(3,HIGH); // green led
  digitalWrite(4,LOW); // blue led
  digitalWrite(5,LOW); // yellow led
  
  delay (250); // wait for a quater second
  //toggle the leds
  digitalWrite(3,HIGH); // green led
  digitalWrite(4,HIGH); // blue led
  digitalWrite(5,LOW); // yellow led
  delay (250); //wait for a quater second
  
  
  //toggle the leds
  digitalWrite(3,HIGH); // green led
  digitalWrite(4,HIGH); // blue led
  digitalWrite(5,HIGH); // yellow led
  delay (250); //wait for a quater second
  loopklaar = HIGH;
  
  }
  else {
      digitalWrite(3,HIGH); // green led
  digitalWrite(4,HIGH); // blue led
  digitalWrite(5,HIGH); // yellow led
  }
  
}
}// go back to the beginning of the loop