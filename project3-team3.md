#Project 3- Team 3
##Members:
* Kaimen Walters
* Steven Jinpeng You
* Hai Li
* Pranay Eedara

##Responsibilities:
## 1.PCB Design


![schematic](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/kaimen.walters/projects/3project/team3pcb1.png)

![schematic](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/kaimen.walters/projects/3project/team3pcb2.png)

This PCB was not used for the final design.

##2.Test Rig
![testrig1](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/kaimen.walters/projects/3project/WP_20151208_14_57_44_Pro.jpg)

![testrig2](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/kaimen.walters/projects/3project/WP_20151208_14_57_30_Pro.jpg)


##3.Mathematical Model   
      

### Measuring Volume of Object:     
       
![](http://i64.tinypic.com/ta4hmc.png)       
    
     
##### FlowChart:     
     
![](http://i66.tinypic.com/10fs1ut.png)       
   
##### Pseudo Code:    
   
![](http://i68.tinypic.com/j08bk7.png)

###Case 2:     
     
![](http://i68.tinypic.com/35c0ww4.png)

### Model Equations     
     
![](http://i67.tinypic.com/313iv52.jpg)    
    
####Method 1     
     
#####Basic formula:
![](http://s27.postimg.org/47wxn8m83/Screenshot_from_2015_11_20_13_12_40.png)

K is a constant. V1 is the voltage of the pump1. C1, C2 are constants. A1 and A2 are areas of the

leaky hole1 and leaky hole2 respectively. H1, H2 are heights of the reservoirs.

#####Flowchart:

![](http://s17.postimg.org/4jfe20w8v/image.png)

#####Pseudo code:

![](http://s7.postimg.org/xn94l0wiz/Screenshot_from_2015_11_20_13_39_44.png)

####Method 2

#####Basic assumption:

The relation between the flow rate and water level height is linear.

#####Flowchart:

![](http://s17.postimg.org/q4kgpmszj/image.png)

#####Pseudo code:

![](http://i68.tinypic.com/23lcnld.png)

## 4. Volume Measurements
Project 3 assignment 1 involves using the flowrate sensor paired with the IR sensor to create an add-on to the current system to compute the volume of any given object after placing inside the water rig.
The calculations involve measuring the flowrate at steady state and then subtracting the steady flowrate with the measured flowrate after the object is dropped and multiplying it with the time taken to reach set point again.
The difference of flowrates multiplied with the time taken represents the integral of flowrate * time. 
The accuracy of our imposed system was within 5-10% of the given volume.

#### Test Results 

1)

**Given Volume**: 275 mL

**Measured Volume**: 246 mL

**Error**: 11%
2)

**Given Volume**: 130-140 mL (Estimate)

**Measured Volume**: 134 mL

**Error**: 4-6%

3)

**Given Volume**: 200 mL

**Measured Volume**: 194 mL

**Error**: 3%

The readings seemed to deviate slightly as the volume increases, however after adjusting the milliliter  per tick value after recalibrating the flowrate, the numbers were much closer.

#### Volume Qt Display

The values and status of the water level system is displayed on the Qt display:

![Qt interface](http://s24.postimg.org/op0f6qjol/scren.png)

The water level and setpoint is shown to indicate if steady state is reached, by calculating the difference between current height and setpoint height, and when the system is ready for the object to be dropped.

When the object is dropped the height of the water level is observed and the pump is then triggered to stop to wait for the water level to fall back to setpoint height. When the water reaches the setpoint threshold once again, the calculation for the volume is then executed. 

The height of the water level at any given time is measured as the blue plot while the setpoint is the green plot. 
Steady state is reached when the difference between the 2 heights are within 10 points, millimeter precision, and retains that height over a period of 10 readings.

The flowrate is measured at all times below the height chart which will help visually display the measured flowrate before, during, and after the object is dropped.

Setpoint is determined by adjusting the bar in the middle to the desired height. The height is measured from the bottom of the tub, 1 being 1 cm from the bottom, 2 is 2 cm from the bottom and so on.
The values of the object's volume will be displayed on the lower right corner along with the other calculated values needed to determine the volume, providing as much data and info as possible.

Lastly the start and stop buttons are programmed to stop and start the system whenever the user desires.



