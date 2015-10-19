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
