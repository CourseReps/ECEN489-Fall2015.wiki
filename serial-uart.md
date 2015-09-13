## Serial/UART Overview

Serial Port and UART functions as a way of communication between the user (via. computer) and the device (e.g. microcontroller). It bridges user inputs with the functions of the device using digital RX/TX pins, which are receiver and transmitter ports, by sending bytes, from the user, which gets destructed into individual bits and then reconstructed at the target location. 
Depending on the device, UART/Serial may be one way (only sending and receiving) or both ways (both sides can receive data and transmit data) or half (both send and receive one at a time). 

## Setup of Serial/UART Communication

Setting up serial ports consists of using an USB connector between a computer and the device to establish a TX/RX availability.
The USB will create a port on the computer designated to the device:  

![](https://i.gyazo.com/37c4ef24b1da8413711b6863aa048557.png)

In the case, it's COM3.
Now using Arduino's IDE, they have a integrated serial monitor:

![](https://i.gyazo.com/7ecc54f9309a4d222eebf69d5822a099.png)