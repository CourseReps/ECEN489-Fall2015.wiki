#I<sup>2</sup>C

I<sup>2</sup>C (inter-integrated circuit) bus is a serial communication protocol requiring only two lines for bidirectional communication between a master and a large number (2<sup>7</sup>) of slaves. Those two lines are typically called SDA and SCLK, for serial data and serial clock.

![I2C bus setup](http://www.totalphase.com/support/article_attachments/200093557/i2c-diagram.png)

##Physical Implementation
I<sup>2</sup>C is considered a bus even though it is a serial protocol. This is accomplished by the open-drain data line, and addressing. The data and clock lines are both attached to pull-up resistors, and the output of any I<sup>2</sup>C device is either grounding the line or high impedance.

##Message Protocol/Timing Requirements
![Timing protocol](https://cdn.sparkfun.com/assets/6/4/7/1/e/51ae0000ce395f645d000000.png)
##Applications
