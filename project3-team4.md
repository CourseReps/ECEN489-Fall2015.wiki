#Project 3 - Team 4
##Members:
* Udaya Bhaskar Kothapalli
* Abhay Anand
* Seungwon Yoon
* Cooper Rehn

##Block Diagram
![Block Diagram](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Project3/Team4/KiCad/BlockDiagram.png)
##PCB
This board used the schematic and layout of Team 5 Project 2 as a starting point, since it worked as expected after fabrication. There were only a few minor changes made to adjust to the new project requirements and also acting on some lessons learned from Project 2.

The first noticeable difference is the size of the board. Much more effort was put into compressing the layout of the board by optimizing the use of space. Since the screw terminal is so long, that dominated the length of the board, but it doesn't extend beyond it and the width was kept at a minimum by using as much of the surface for components as possible. The solenoid was replaced by the second pump for the PID, and the second flow sensor replaced by the second IR sensor. Also, the RGB LED was changed from a PWM LED to an I2C LED, removing three resistors from the design, also creating space on the board. The soloenoid and low water LEDs were removed as they serve no purpose in this design, and a new LED was put on the +5V line to show that the regulator is functioning properly.

The biggest functional change came in three new switches, one toggle switch for each pump to be able to turn them off without removing the power from the board to keep the Teensy running and connected over bluetooth for debugging, and also a normally-closed push-button on the +5V input to the Teensy to be able to give the Teensy a hard reset without unplugging the whole board. These changes take what was learned from the first board to optimize space and functionality, and add ease to debugging without constantly unplugging the circuit. There are top and bottom ground pours not shown in this picture to better see the traces. The top pour can be seen in the 3D rendering of the board.

![PCB Layout](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Project3/Team4/KiCad/Layout.png)

![3D View](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Project3/Team4/KiCad/3D.png)
##Mathematical Model
###Scenario 1: Single Tank Model
![Single Tank Model](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/abhaysanand/3project/Images.jpg)

