Bekijk hier de video: [Video](https://www.youtube.com/watch?v=kHC8KRdhE24)



**De code die we hiervoor gebruikte:**

<br>int switchState = 0;</br>
<br>int loopklaar = 0;</br>

<br>`void setup() {`</br>
  <br>// put your setup code here, to run once:</br>
<br>`pinMode(3,OUTPUT);`</br>
<br>`pinMode(4,OUTPUT)`;</br>
<br>`pinMode(5,OUTPUT)`;</br>
<br>`pinMode(2,INPUT)`;</br>

}

<br>`void loop() {`</br>
  <br>// put your main code here, to run repeatedly:</br>
<br>`switchState = digitalRead (2);`</br>

<br>`if(switchState == LOW){`</br>
  <br>//button is not pressed</br>
  <br>`digitalWrite(3,LOW); // green led`</br>
  <br>`digitalWrite(4,LOW); // blue led`</br>
  <br>`digitalWrite(5,LOW); // yellow led`</br>
  
  <br>loopklaar = LOW;</br>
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