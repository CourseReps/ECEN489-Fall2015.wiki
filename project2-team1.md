# Project 2 - Team 1
## PCB Design, PID Control & 3-D Modelling
### Team Members
* Abhay Anand
* Kartic Bhargav
* Thomas Branyon

## Responsibilities
### 1. PCB Layout Design & Fabrication
The first PCB design relied on soldering wires into thru-holes. This was a poor design and likely caused some of the issues that made the initial design ineffective. The second design is shown below:
![](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/tbranyon/Project2/board.bmp)
This design calls for screw terminals to connect the motor and peripherals. It has optional inputs for a second motor/pump drive, a solenoid, and a flow sensor, in addition to the standard pump and IR connections. The top and bottom layer are filled in with GND pours, which are tied together all around the board with vias to improve EMC/EMI performance and ensure the ground planes don't drift apart in voltage (ground shift). Capacitors were added to the input and output of the voltage regulator to improve voltage regulation and noise performance. 

### 2. Input Signal Processing and Pump Actuation
There are two inputs that this system takes:
1. IR Sensor: The IR sensor senses the distance to current water level in the tank.
2. Water Level Setpoint: This is a user-defined input that accepts a desired setpoint for the expected height of water in the tank (measured from the bottom).

The IR sensor gives an analog voltage output - the closer the object, the higher the voltage output and vice versa. This analog voltage is read on a 10-bit analog-in pin on the Teensy (min:0 and max: 1023). We observed a large fluctuation for the IR sensor values (about +/-100) for a steady height of water level. To dampen this fluctuation, a low-pass filter is used.
This filtered value is then used to calibrate the IR sensor.

To smoothen out the flow required to reach the height of water level specified as input, a PID controller is used. 

### 3. 3-D Modelling using SolidWorks
A few components that were needed to connect the provided apparatus were designed & printed. The list of components modeled is as follows:  

a) Funnel to connect the Flowtube with the TopTank: This also included additional facility to mount the funnel onto the SupportTube and connect the FeedbackTube.

b) Lid for the TopTank: This included room to insert the nozzle extending from the TopTank as well as adquate thickness to mount the IRSensor at the bottom.