# Project 3 - Team 1
# Managing Water Resources - Interconnected tanks
## Team Members
* Kartic Bhargav
* Xiangdong Yu
* Kan Zhang
* Thomas Branyon

## Responsibilities
### 1. Mathematical Modelling of Flow
####_Case 1 - Measuring the Volume of an object_
**Basic Principle:** The Volume of an object can be calculated by integrating the flow rate with time.
 
![](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/karticbhargav/Project3/images/V.PNG)  

Here t is the time taken by the flow to once again reach steady state. 


![](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/karticbhargav/Project3/images/Tank1.PNG)


We can calculate the outgoing flow rate (from the bottom of the tank) by the following continuity equation (A.v is a constant). The incoming flow rate would almost be close to zero. [Phi is a constant = 0.95]

![Qout](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/karticbhargav/Project3/images/Qout.PNG)

**Code:**
* We assumed the 2 tanks are at heights h1 and h2.  
* Regardless of the PID control as dropping the object will increase the water level for sure, we will have the net flow rate to be:  ![Q2(t)Equation](http://i67.tinypic.com/vghslu.png)    
* From the equation, we can get a updating net flow rate with processing time moving.  

    Q2.extend([(math.pi*pow(D, 2)/4)*phi*math.sqrt(2*g*(h2))])  
    V = V - Q2[i]*(T[i]-T[i-1])  
    h2 = V/A;  
    VolOfStone = VolOfStone + Q2[i]*(T[i]-T[i-1])  
    



**Results:**


![Q2 vs t](http://i67.tinypic.com/afa987.png)







####_Case 2 - Flow Stabilization between interconnected tanks_
**Basic Principle:** Flowrate (Q) in the interconnecting pipe between 2 tanks can be modeled with the pressure difference that exists between its two ends.

![](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/karticbhargav/Project3/images/Qint.PNG)

where D is the Diameter and L is the Length of the interconnecting pipe. Eta is the viscosity of the fluid and Rho is its density. dh is the difference between the current heights of the 2 tanks.

![](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/karticbhargav/Project3/images/IntTanks.PNG)


**Code:**
* The 2 tanks are at heights h1 and h2. 
* Flowrates entering the tanks (InFlow) via the pumps are Qin1 and Qin2 (Output of the PID). 
* Diameters of bottom pipes channeling the outflow are D1 & D2, with flowrates Qout1 & Qout2 respectively. 
* The Diameter of the interconnecting pipe is D3. 

Hence the Netflow across each Tank would be Inflow - Outflow = Qin - Qout (+) Qint. Qint would be added or subtracted to the Netflow based on whether h1>h2 or h2>h1.

    Qin1 = flowrate1;
    Qin2 = flowrate2;
    Qout1 = Pi*D1*D1/4*Fi*sqrt(2*G*h1);
    Qout2 = Pi*D2*D2/4*Fi*sqrt(2*G*h2);
    Q3 = Pi*D3*D3*D3*D3/128/YITA*1000*G*dh/L;
    dQ1 = Qin1+flag*Q3-Qout1;
    dQ2 = Qin2+(-1)*flag*Q3-Qout2;
    Vol1 = Vol1 + dQ1*T1;
    Vol2 = Vol2 + dQ2*T1;
    h1 = Vol1/(Pi*R1*R1);
    h2 = Vol2/(Pi*R2*R2);



**Results/UI:**

![Qt UI](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/karticbhargav/Project3/images/Screenshot%20from%202015-11-17%2018_18_36.png)





####_Case 3 - Measuring the Volume of 2 objects simultaneously_  
  
  

### 2. PCB Layout Design
![](https://github.com/CourseReps/ECEN489-Fall2015/blob/master/Students/tbranyon/Project3/board.bmp)
This board has connections for two pumps, two IR sensors, and one flow meter through two 4-pin screw terminals. Decoupling/regulation caps have been added to power traces and GND vias are placed around the board for EMI/EMC performance.