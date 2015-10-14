# Project 1 - Team 3
## Sensing, Actuation, and Data Visualization
### Members and Responsibilities
* Hai Li - Data Visualization
* Keaton Brown - Hardware
* Thomas Branyon - Interfaces and Networking


## Hardware


## Interfaces and Networking
The NUC and Teensy are linked together over Bluetooth using the Serial Service Profile. Every 250ms, the NUC server sends a request for data ("1", or ASCII value 49) to the Teensy. When the Teensy sees this, it responds with the IR reading, the pump rate, the flow rate, and the solenoid state (1=on, 0=off), in one line, separated by spaces and ending with a newline. This data is read in by the NUC server and stored into an SQLite database along with the current Unix timestamp and IP of the NUC hosting the program.

## Data Visualization
