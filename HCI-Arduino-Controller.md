MODBOUNCE was originally designed to be played using the keyboard arrow keys. However gesture control can be very useful and intuitive particularly in a performance context. Whilst I have only made use of accelerometer data so far, the GY521 MPU6050 allows much more potential for gestural recognition and gesture mapping using its gyroscope data, which can be explored in future development. Please explore the other WIKI pages for further information and insight into the development of MODBOUNCE. Code for the controller compatible version of the game (Processing and Arduino sketches) can be found [HERE](https://github.com/LOK47/ModBounce/tree/master/ModBounce2_1_1__7MU007_) 


### Building the Controller

**Required Hardware**
* Arduino Uno + USB A to B cable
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

Here is a short demo of myself building the controller from scratch; [Controller Building Demo](https://vimeo.com/270977864)

**Connections**
* VCC to 3.5V
* GND to GND (ground to ground)
* SCL to A5 (analog pin 5)
* SDA to A4 (analog pin 4)
* INT to Digital pin 2


### Getting the Raw Values
Once the controller is built, there are a few libraries that need to be downloaded and installed in order to access the raw values. 

1. IC2dev and MPU6050 libraries can be downloaded by clicking on this link [Download Libraries](https://github.com/jrowberg/i2cdevlib/zipball/master)
2. Unzip the .rar file and find the Arduino folder
3. Copy the I2Cdev and MPU6050 folders into your Arduino library folder, e.g. Users\YourName\Documents\Arduino\libraries (will vary depending on your operating system and folder location) 
4. There is a short code example on the Arduino Playground website which will allow you to read the raw values from your sensor. This can be found 
[HERE](https://playground.arduino.cc/Main/MPU-6050#short)
5. Plug in the Arduino using the usb A to B cable, verify the Arduino sketch and upload to your arduino
6. Open the serial monitor and make sure the baud rate in the bottom right corner is identical to the rate in your code, 115200 seems to work well for this project (you can find this in the setup function within the sketch).
 
Now we can simplify the code for the purpose of using it with the ModBounce game. 

Because the controller is only being used to move the ball up/down/right/left in a 2D environment, we only the accelerometer data for 2-axis' - X and Y. The example code reads data for accelerometer, gyroscope and temperature. We can delete all lines of code that we don't need, leaving this;
![](https://github.com/LOK47/ModBounce/blob/master/Documentation%20Images/Arduino%20sketch1.png)

If you upload the above code to your arduino and run the serial monitor, you should start receiving the X and Y raw values
![](https://github.com/LOK47/ModBounce/blob/master/Documentation%20Images/Serial%20Monitor1.png)

As you can see the values are quite high and difficult to read, so they must be mapped to a smaller range (after much experimenting, -2 to 2 works best for the ball speed) and reformatted so that we only have numbers displaying in the serial monitor, on a new line for each reading, to make the values easier to use in processing. 
![](https://github.com/LOK47/ModBounce/blob/master/Documentation%20Images/Arduino%20sketch2.png)
![](https://github.com/LOK47/ModBounce/blob/master/Documentation%20Images/Serial%20Monitor2.png)

### Using the Raw Values in Processing

All the following instructions have already been implemented in the 7MU007 version of MODBOUNCE, however I will walkthrough the implementation step-by-step;

1. We will be using the Serial library for processing which should come with processing but can be downloaded here [Serial Library](https://github.com/processing/processing/tree/master/java/libraries/serial). 

2. Import the serial library into the processing sketch and create a variable at the top of the main sketch 'Serial myPort;'

3. Initialise the Serial variable within the setup function and set the port number to whichever port number your Arduino occupies on your computer, mine is 4. To see your list of ports, use this line of code;

`printArray(Serial.list());`

![](https://github.com/LOK47/ModBounce/blob/master/Documentation%20Images/Processing%20setup.png)

4. We can now capture the raw values from the serial monitor into an array, using a function called serialEvent() in which we can use the read method 'readStringUntil', allowing us to tell Processing to read the string only until a new line ('\n')

![](https://github.com/LOK47/ModBounce/blob/master/Documentation%20Images/Processing%20serial.png)

5. If the value is _not_ null, we create another variable (mpuValue2) to put the trimmed string into. Which must be split (because we need separate X and Y values), converted into integers and put into an array.  

6. Assign new variables (xVal, yVal) for each index of the array which contains the newly converted integers

7. Use new X and Y variables as vector values when applying linearImpulse function to each ball in the game. As shown below, I have multiplied the x and y value by -1 to add variation to the chaos balls so the move in an opposite direction to the players ball

![](https://github.com/LOK47/ModBounce/blob/master/Documentation%20Images/Processing%20control.png)