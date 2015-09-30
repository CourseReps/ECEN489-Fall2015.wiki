#What's Signal Conditioning
Signal Conditioning is one process in signal processing. Before processed in MCU(Arduino), signals acquired from sensors must be conditioned to meet the demand of the MCU . Before used to control the devices, signals processed by MCU also must be conditioned to meet the demand of power system.  
![](https://github.com/wszk1992/hello-world/blob/master/pictures/Screenshot%20from%202015-09-29%2016_26_32.png?raw=true)
![](https://github.com/wszk1992/hello-world/blob/master/pictures/Screenshot%20from%202015-09-29%2016_26_53.png?raw=true)

#Example 1
Generally, the output of sensors is resistance. To become an available input for Arduino, it's important to build a circuit to convert the change of resistance to the change of voltage(lower than 5V).  
![](https://github.com/wszk1992/hello-world/blob/master/pictures/Screenshot%20from%202015-09-29%2017_22_12.png?raw=true)

#Example 2
As the only function of MCU is processing the signal, buffer, as a signal conditioner, is necessary to drive objects/devices(like LEDs) with power system, especially high power loads.  
![](https://github.com/wszk1992/hello-world/blob/master/pictures/Capture.PNG?raw=true)

#Combined Examples
Through combining Ex1 and Ex2, we get a complete project about using photoresistance to control LEDs.
 ![](https://github.com/wszk1992/hello-world/blob/master/pictures/Capture1.PNG?raw=true)

#Reference
 [Signal Conditioning in WIKI](https://en.wikipedia.org/wiki/Signal_conditioning)  
 [Filter](https://en.wikipedia.org/wiki/Filter_(signal_processing))   
 [Amplifier] (https://en.wikipedia.org/wiki/Amplifier)