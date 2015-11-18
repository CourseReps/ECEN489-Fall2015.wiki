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
![Single Tank Model](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/abhaysanand/3project/Image_SingleTank.jpg)

In this sub-section, a mathematical modelling of a single tank, as shown above, will be explained.

The user may input a desired setpoint for the water level in the tank (measured from the bottom). The pump output is controlled by a PID controller which takes in the current IR sensor height as the input, and controls the pump PWM to reach the desired setpoint. This is the scenario that is being modeled here.

Let us assume that the input flow rate (Qi) is linearly proportional to the pump PWM value and that the maximum flow rate supported by the in-flow tube is 5 liters/min. The output flow rate (Qo) can be calculated using the formula:

    Qo = Cd * A * sqrt(2*g*H)

    Cd = Discharge coefficient
    A = Cross-sectional area of tank
    g = Acceleration due to gravity
    H = current height of water

Theoretically for a cylindrical valve the Cd = 0.61. Once both these values are known, summation of the difference between Qi and Qo multiplied by the sample time will give the volume of water in the tank.

The PID equation can be modeled as shown below:

    output = (Kp * error) + summation(ST*Ki*error) - (Kd * (input-prevInput) / ST)

    Kp = Proportional constant
    Ki = Integral constant
    Kd = Differential constant
    error = setpoint - input
    ST = Sample time
    prevInput = Input of previous sample

This output is the variable that controls the pump and hence the Qi.

####Sudo-code:

Algo-1: Based on Height measured from IR readings. In this approach the IR readings are stored once the level is greater than a threshold value. To find the time taken to discharge a time measurement between the rise in water level and drop in water level to the steady state.
 
    WHILE (IRreading > threshold)
       Initialize count[], IRreading[] and FlowRates[] arrays;
    ENDWHILE
    TIME = count(MaxIRreading) - count(SetpointHeight);
    
    LoopOver TIME {
    Netflow = Difference FlowRates[];
    Volume = Volume + Netflow; 
    }

Algo-2: Based on cycle time measurement. Here in this approach the time taken for the water level to rise and drop from the steady state is measured. 

    WHILE (IRreading > threshold)
      Compute Qnet;
      Volume = Volume + Qnet*SampleTime;
    ENDWHILE

   
    


