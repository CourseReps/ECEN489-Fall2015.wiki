# Bluetooth
## Arduino HC-06 Bluetooth Module

### setup

Code:
`#include <SoftwareSerial.h>

SoftwareSerial BTSerial(11,10);

void setup() {
  Serial.begin(9600);
  BTSerial.begin(9600);

}

void loop() {
  if(BTSerial.available())
    Serial.write(BTSerial.read());
  if(Serial.available())
    BTSerial.write(Serial.read());
}`

###Connection
![](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Tutorials/bluetooth/arduino_hc_06.jpg)


