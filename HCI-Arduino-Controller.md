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

1. IC2dev and MPU6050 libraries can be downloaded by clicking on this link [Download Libraries](https://github.com/jrowberg/i2cdevlib/zipball/master)
2. Unzip the .rar file and find the Arduino folder
3. Copy the I2Cdev and MPU6050 folders into your Arduino library folder, e.g. Users\YourName\Documents\Arduino\libraries (will vary depending on your operating system and folder location) 
4. There is a short code example which will allow you to read the raw values from your sensor. This can be found 
[HERE](https://playground.arduino.cc/Main/MPU-6050#short)