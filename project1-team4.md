# Project 1 - Team 4
## Sensing, Actuation, and Data Visualization
### Members and Responsibilities
* Blade Roybal
* Kaimen Walters
* Steven Jinpeng You
* Travis Taghavi


## Hardware
The hardware used in this project consisted of the NUC, Teensy, and the circuit board for regulating and connecting the sensors to the Teensy. Ubuntu was installed onto the NUC along with the necessary software programs such as QT and blueman to help read the values from bluetooth consistently. 

## Interfaces and Networking
Four sensors are used to read through the Teensy using the digitalRead/analogRead function.
* IR Sensor
* Flow Sensor
* Relay (Solenoid)
* Pump 

The four sensors are being read through Bluetooth communication, HC-06, and read using blueman functionalities on Ubuntu. The NUC reads and records the values every second and sends the Team ID, IR Sensor reading, Flow Rate, Pump PWM reading, and Solenoid state (relay) into the SQlite database. 

## Data Visualization
