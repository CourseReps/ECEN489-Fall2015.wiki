# Project 1 - Team 2
## Sensing, Actuation, and Data Visualization
### Members and Responsibilities
* Pranay Eedara - Interfaces and Networking
* Kan Zheng - Data Visualization
* Anthony Ramirez - Hardware


## Hardware


## Interfaces and Networking	
	
The teensy board communicates with the NUC using Bluetooth. It uses the SoftwareSerial library to send the data through Bluetooth.

The NUC communicates with the central server using TCP connection and with the TeensyBoard using Bluetooth. It uses Qt Bluetooth API to establish the Bluetooth connectivity with the teensy board, and Boost libraries to establish the TCP connection with the central server.	
	
The NUC communicates concurrently with the teensy board and the central server using QThreads. The communication with the teensy board is implemented in the main thread whereas the communication with the central server is implemented in a worker thread. In main thread, the NUC receives the data from the teensy board periodically and stores them into a database.  In worker thread, the NUC listens for a TCP connection from the central server and upon accepting a socket connection, it sends the latest data to the central server.		
	
The central server communicates with all the NUC's using tcp connection and polls the NUC's periodically for getting the latest data till that timestamp and stores them into a database.
	


## Data Visualization
IDE: Qt creator 3.5.0 (Qt 5.5.0 for Linux 64-bit) with QcustomPlot widget 

In the part of Data Visualization, datas in database are shown in visualizing interface. There are three graphs and one switch in the interface:    

* Graph 1: Show the curves of flow rate on time 
* Graph 2: Show the curves of pump rate on time 
* Graph 3: Show the curves of distance on time
* Switch: Show the state(open/close) of solenoid

For the client, each graph has one curve showing the data got from each local hardware.    
For the central server, each graph has the whole curves from different clients.
