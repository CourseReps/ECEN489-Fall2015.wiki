#What's Signal Conditioning
Signal Conditioning is one process in signal processing. Before processed in MCU(Arduino), signals acquired from sensors must be conditioned to meet the demand of the MCU . Before used to control the devices, signals processed by MCU also must be conditioned to meet the demand of power system.  
![](https://github.com/wszk1992/hello-world/blob/master/pictures/Screenshot%20from%202015-09-29%2016_26_32.png?raw=true)
![](https://github.com/wszk1992/hello-world/blob/master/pictures/Screenshot%20from%202015-09-29%2016_26_53.png?raw=true)

#Example 1
Generally, the output of sensors is resistance. To become an available input for Arduino, it's important to build a circuit to convert the change of resistance to the change of voltage(lower than 5V).  
![](https://github.com/wszk1992/hello-world/blob/master/pictures/Screenshot%20from%202015-09-29%2017_22_12.png?raw=true)

#Example 2
As the only function of MCU is processing the signal, buffer is necessary to drive objects/devices(like LEDs and motors) with power system.  
![](https://github.com/wszk1992/hello-world/blob/master/pictures/Capture.PNG?raw=true)

Commonly used amplifiers on signal on conditioning include sample and hold amplifiers, peak detectors, log amplifiers, antilog amplifiers, instrumentation amplifiers and programmable gain amplifiers.

  ![](https://upload.wikimedia.org/wikipedia/commons/thumb/4/41/Op-Amp_Inverting_Amplifier.svg/300px-Op-Amp_Inverting_Amplifier.svg.png)  

##Converting  
The type of signal may not meet the input requirement of processor. Through converting the type, the signal will be easy to process.   
For example, DC-AC converters(inverter), Current-to-Voltage converters, Analog-to-Digital converters(ADC).  
![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f0/ADC_Symbol.svg/570px-ADC_Symbol.svg.png)

##Isolation
Signal isolation must be used in order to pass the signal from the source to the measuring device without a physical connection: it is often used to isolate possible sources of signal perturbations. Also notable is that it is important to isolate the potentially expensive equipment used to process the signal after conditioning from the sensor.  

#Reference
 [Signal Conditioning in WIKI](https://en.wikipedia.org/wiki/Signal_conditioning)  
 [Filter](https://en.wikipedia.org/wiki/Filter_(signal_processing))   
 [Amplifier] (https://en.wikipedia.org/wiki/Amplifier)