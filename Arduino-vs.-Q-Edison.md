Bekijk hier de video: [Video](https://www.youtube.com/watch?v=kHC8KRdhE24)



**De code die we hiervoor gebruikte:**

int switchState = 0;
int loopklaar = 0;

<br>`void setup() {`</br>
  <br>// put your setup code here, to run once:</br>
<br>`pinMode(3,OUTPUT);`</br>
<br>`pinMode(4,OUTPUT)`;</br>
<br>`pinMode(5,OUTPUT)`;</br>
<br>`pinMode(2,INPUT)`;</br>

}

void loop() {
  <br>`// put your main code here, to run repeatedly:`</br>
<br>switchState = digitalRead (2);</br>

if(switchState == LOW){
  `//button is not pressed`
  digitalWrite(3,LOW); // green led
  digitalWrite(4,LOW); // blue led
  digitalWrite(5,LOW); // yellow led
  
  loopklaar = LOW;
}
else {
  if (loopklaar == LOW){
  `//when button is pressed`
  digitalWrite(3,HIGH); // green led
  digitalWrite(4,LOW); // blue led
  digitalWrite(5,LOW); // yellow led
  
  delay (250); // wait for a quater second
  `//toggle the leds
  digitalWrite(3,HIGH); // green led
  digitalWrite(4,HIGH); // blue led
  digitalWrite(5,LOW); // yellow led
  delay (250); //wait for a quater second
  
  
  `//toggle the leds`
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
`}// go back to the beginning of the loop`