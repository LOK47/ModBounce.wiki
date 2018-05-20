### Building the Controller

**Required Hardware**
* Arduino Uno + USB cable
* GY521 MPU-6050 Accelerometer/Gyroscope 
* 5x Male to Male Jumper Cables (different colours help!) 
* Mini breadboard (If you're not using a breadboard, male to female jumper cables can be used and attached directly to the MPU6050 pins) 

**A few things about the MPU6050**
* The MPU-6050 contains an accelerometer and gyroscope in a single chip
* Captures all 3-axis (x, y, z)channel simultaneously 
* Uses the I2C-bus to communicate with the Arduino
* Has its own voltage regulator 

I built the controller using the following diagram
![](https://github.com/LOK47/ModBounce/blob/master/Documentation%20Images/Arduino%20MPU6050.png)


Once the controller is built, there are a few libraries that need to be downloaded and installed in order to access the raw values. 

1. IC2dev and MPU6050 libraries can be downloaded by clicking on this link [https://github.com/jrowberg/i2cdevlib/zipball/master](I2Cdev and MPU6050 Libraries)



[HERE](https://playground.arduino.cc/Main/MPU-6050)