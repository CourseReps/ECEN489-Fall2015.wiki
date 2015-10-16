# Project 1 - Team 1
## Sensing, Actuation, and Data Visualization
### Members and Responsibilities
* Kartic Kaveripuram Ramasamy
* Abhay Anand
* Cooper Rehn - hardware


## Hardware
There were multiple equations found for the water flow sensor in converting frequency into L/m or L/h that did not agree, and no reliable datasheet was found. I set the pump at a constant PWM, and timed how long it took to fill .5 L, this was done at 3 different PWMs, and it was found that the ratio was 33 Hz/L/min. Using this equation to get reliable L/min values, the pump was ran in 25 PWM steps three times, recording the flow rates for their respective PWM values. This was run three times, then the average of the values was plotted and a 3rd degree polynomial was used to fit the curve. These coefficients were put into the teensy sketch to let it accept a value in Lpm and set the pump to the correct PWM.
![pump calibration curve](http://i.imgur.com/rdqkBve.png)

The IR sensor that we have now is simply a proximity detector, where it's output is driven low if it detects an object within ~15 cm. eventually this will be replaced by a true range detector, but at the moment it simply gives a true/false is there something there.

The solenoid valve is currently being imitated by a simple relay. a 2N7000 MOSFET is used to control 5V from the regulator across the coil to provide reliable action of the relay.

Currently the circuit is not soldered to the protoboard. this is due to the wrong IR sensor, the relay/solenoid proxy, and a lack of a socket for the Teensy. The parts were instead laid out cleanly on a breadboard, and wires cut to look as clean as possible.

The Teensy sketch is located in /ECEN489-Fall2015/Students/Cooper95/Project 1, and this includes the bluetooth communication done by Abhay, and a temporary way to give serial commands for demonstration purposes.

## Interfaces and Networking


## Data Visualization

