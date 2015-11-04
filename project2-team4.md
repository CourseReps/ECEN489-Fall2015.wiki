#Scope   

The goal of this project is to build a draining environment to test flow control of the pump using PID. The draining environment is similar in concept to that of a water tower. The water drains from a upper reservoir to a lower reservoir at a set rate while an IR sensor in the upper reservoir communicates with the arduino to control the pump rate to set the water level at specific heights.

![Project 2 Diagram](http://i.imgur.com/pmT1E8E.png)

This project will be build on top of Project 1 using an additional heigh adjustment bar in the QT interface, PID control of the pump, an enclosed testing environment, custom 3D printed connectors for the testing environment, and a PCB to replace the breadboard used in Project 1.

#Components of Project  
#### QT Configuration 


#### 3D Printing and Structure Layout

The complete design is to be constructed using clear plexiglass tubes of varying dimensions held together with custom 3D printed parts.

While the parts are currently being constructed, an improvised version of the setup was built using two plastic cups separated vertically by a piece of plywood. The tubing goes from the bottom cup filled with water through the pump to the top of the upper cup. The upper cup has a hole cut in the bottom to allow draining. Different draining speeds is controlled by covering up the hole with different amounts of duct tape. An IR sensor is held above the water level while testing is occurring. 

#### PCB Design   



#### IR Sensing and PID Controls

To properly relate the IR to distance, the output of the serial port needed to be taken with relation the distance it was measured at. Multiple readings were taken every 2 cm and plotted via Matlab and Microsoft Excel. A power function was fit to the data points to generate accurate estimations for all distances not manually entered. The generated power function is used in the arduino code to determine accurate distance readings.

The PID controls...

