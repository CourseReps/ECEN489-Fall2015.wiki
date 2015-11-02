## Team Members
* Pranay Kumar
* Kan Zhang
* Jinpeng You

## Responsibilities
* Create working PID Arduino Code for Teensy 3.1
* Communicate between Nuc (via QT) and Teensy to determine setpoints and read values.
* Fabrication of PCB and 3-D Printing of water plant model.

## Water Management
Project 2 consists of programming the controls for managing a consistent water level. 
PID library was used to program the Teensy board through arduino IDE. We used the IR sensor as input value for the PID control function, voltage to pump as output and setpoint height as setpoint. 
 
The IR sensor is read in using analog pins, returning a value between 0-1023. The value is then calibrated and converted to centimeter values in order to determine how far away the water level is from the setpoint. 
PID controls will then provide the appropriate pump voltage to increase or decrease the water level to meet the setpoint. 

We used very passive coefficients for our PID control to ensure that the pump does not jump from highest voltage to 0 whenever the setpoint is not met. It will gradually decrease in voltage once the setpoint is almost met, and will have a consistent pump speed once the setpoint is hit. 

Our code is shown here:
![](https://i.gyazo.com/344650662b5a1b2eb7f279445a107254.png)

This is the PID portion of the program. The Coefficients and the initialization are displayed in the setup.

![](https://i.gyazo.com/a9203b1bacb410e71da63cfc5d2fd28d.png)

This is the main portion of the code for computing the PID and executing the loop.

![](https://i.gyazo.com/82079fafb07009a3c56cbbddd9ca8e5c.png)

This is the portion for reading in the values for height to be used to compare to the setpoint.

Using bluetooth communication with the Nuc, the setpoint can be changed according to the user.
