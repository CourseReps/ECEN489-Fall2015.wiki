#What's Signal Conditioning
Signal Conditioning is one process in signal processing. Before processed in MCU(Arduino), signals acquired from sensors must be conditioned to meet the demand of the MCU . Before used to control the devices, signals processed by MCU also must be conditioned to meet the demand of power system.

![](https://lh6.googleusercontent.com/mOQz5mkdV34eB2-Kq9ZpdQCByrEk9ycReC_kMgfEBbqOE15JwLL-XE7LEEWXoz_eCC2ZxvQM-1XxpItUba32tnaNEnRDkUyhncek=w1831-h805)
![](https://lh6.googleusercontent.com/kGWFwFUNi-uW-6VlYUoSp6iHMbBeA91qVfQZRcWNs8cPvusirRYAksdjd14HiGdmR5MCVzFMA5hkU9F6nph1WWqIYPtqvAeTQG9j=w1831-h805)

#
![](https://lh5.googleusercontent.com/_7BwtvuJDT9TKAWb2gbNFBcLaXOz6YlTkPK6iTohYVOGdMxlTaO_VU2ZFaGvjkrTZlT6NWSDSttRb30=w1831-h805)



##Amplifying
Signal amplification performs two important functions:   
1. Increases the resolution of the input signal  
2. Increases its signal-to-noise ratio.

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