#  Latching Power Switch with Auto Power Off and On

This project demonstrates a **latching power switch circuit** using Arduino.  
-  Pressing the button latches the circuit and turns power **ON**.  
-  The circuit automatically turns **OFF** after a set duration.  
-  After a delay, the system automatically turns **ON** again.  

---

## Components
- Arduino UNO  
- PMOS and NPN transistors  
- Push button  
- Resistors  
- Breadboard & jumper wires  

---

##  Arduino Code

```cpp
const int buttonPin = 2;   // Pin number for the push button
const int latchPin = 5;    // Pin used to latch power ON/OFF
const int pwmPin = 9;      // PWM output pin for controlling power level

const unsigned long onDuration = 10000;  // Duration to stay ON (10 seconds)
const unsigned long offDuration = 5000;  // Duration to stay OFF (5 seconds)
unsigned long lastButtonPress = 0;       // Stores last button press time
bool isPowered = false;                  // Tracks current power state (ON/OFF)

void setup() {
  pinMode(buttonPin, INPUT);    // Set button pin as input
  pinMode(latchPin, OUTPUT);    // Set latch pin as output
  pinMode(pwmPin, OUTPUT);      // Set PWM pin as output
  digitalWrite(latchPin, LOW);  // Initially power is OFF
  analogWrite(pwmPin, 0);       // PWM output is set to 0 (no power)
  Serial.begin(9600);           // Start serial communication for debugging
}

void loop() {
  int buttonState = digitalRead(buttonPin);  // Read the state of the button
  
  // If button is pressed and power is currently OFF
  if (buttonState == HIGH && !isPowered) {
    isPowered = true;                      // Set power state to ON
    lastButtonPress = millis();             // Record the time of button press
    digitalWrite(latchPin, HIGH);           // Latch power ON
    analogWrite(pwmPin, 64);                // Set PWM output to 25% power
    Serial.println("Power ON");             // Print status
  }
  
  // If power is ON and onDuration has passed, turn power OFF
  if (isPowered && millis() - lastButtonPress >= onDuration) {
    digitalWrite(latchPin, LOW);            // Latch power OFF
    analogWrite(pwmPin, 0);                  // Set PWM output to 0 (no power)
    isPowered = false;                       // Update power state to OFF
    lastButtonPress = millis();               // Record the time power turned OFF
    Serial.println("Power OFF");              // Print status
  }
  
  // If power is OFF and offDuration has passed, auto turn power ON
  if (!isPowered && millis() - lastButtonPress >= offDuration) {
    isPowered = true;                        // Set power state to ON
    lastButtonPress = millis();               // Record the time auto ON happened
    digitalWrite(latchPin, HIGH);             // Latch power ON
    analogWrite(pwmPin, 64);                  // Set PWM output to 25% power
    Serial.println("Auto Power ON");          // Print status
  }
}
```
---

## Tinkercad Simulation  
Try it online:  
[View Project on Tinkercad](https://www.tinkercad.com/things/5IhOZ4lafz0-brilliant-allis-bojo)

---

## Author: Eman Alnahdi.


