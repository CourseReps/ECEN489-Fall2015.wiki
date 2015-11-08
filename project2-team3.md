## Team Members
* Pranay Kumar
* Kan Zhang
* Jinpeng You

## Responsibilities
* Create working PID Arduino Code for Teensy 3.1 to manage water levels.
* Communication between Nuc (via QT) and Teensy to determine setpoints and relay values.
* Fabrication of PCB and 3-D Printing of water plant model.

## Water Management
Project 2 consists of programming the controls for managing desired water levels. 
PID library was used to program the Teensy board through Arduino IDE. We used the IR sensor as input value for the PID control function, voltage to pump as output and desired height as setpoint. 
 
The IR sensor is reading distance using analog pins, returning a value between 0-1023. The value is then calibrated and converted to centimeter values in order to determine how far away the water level is from the setpoint. 
PID controls will then provide the appropriate pump voltage to increase or decrease the water level to meet the setpoint. 

We used very passive coefficients for our PID control to ensure that the pump does not jump from highest voltage to 0 whenever the setpoint is not met. It will gradually decrease in voltage once the setpoint is almost met, and will have a consistent pump speed once the setpoint is hit. 

To meet the desired setpoints in centimeter precision, we calibrated and tested the IR sensor to every centimeter, from 2 to 15, then hard coded the value range for each in order to provide the same range to the user. 

In order to interact with the user, Bluetooth is used to communicate with the user's Qt GUI. 

