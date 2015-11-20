# Problem 1
## Description

DIAGRAM HERE

This problem involves a single rig, and finding the volume of an object dropped into the top portion. The top portion of the rig is a "leaky bucket", where water is flowing out of the rig into a reservoir at the bottom. The water pump pulls water out of the reservoir and pumps it into the top portion. The water pump is controlled by a PID controller, which pumps water into the top reservoir to set the water to a set height. 


## Mathematical Model



## Calibrating and Finding Values

Because we may not be able to (or want to) measure various values, we can perform some tests to find these values. 

First, we can find the flow out of the leaky bucket. To do this, we can set the PID controller set point to any height, and wait for the water level to become steady. At this point, the flow into the system will be equal to the flow out. Then, measuring the flow in will give the flow out of the system. To get even more accurate values, we can perform this test at a number of set heights, and derive a function from height to flow out.

Similarly, we can find the area of the top portion of the system by measuring the flow out at different heights. For example, we can set the Setpoint to height 5, and wait for the water level to steady. Then, we can set the Setpoint to height 10, and use the above mentioned function to get the amount of volume added to the top chamber by increasing the height 5 cm. From here, we can divide this volume by the height change and find the Area and Diameter of the top portion.

## Pseudocode