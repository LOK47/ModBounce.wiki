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


Once the controller is built, there are a few libraries that need to be downloaded and installed in order to access the raw values. 

1. IC2dev and MPU6050 libraries can be downloaded by clicking on this link [Download Libraries](https://github.com/jrowberg/i2cdevlib/zipball/master)
2. Unzip the .rar file and find the Arduino folder
3. Copy the I2Cdev and MPU6050 folders into your Arduino library folder, e.g. Users\YourName\Documents\Arduino\libraries (will vary depending on your operating system and folder location) 
4. There is a short code example on the Arduino Playground website which will allow you to read the raw values from your sensor. This can be found 
[HERE](https://playground.arduino.cc/Main/MPU-6050#short)
5. Plug in the Arduino using the usb A to B cable, verify the Arduino sketch and upload to your arduino
6. Open the serial monitor and make sure the baud rate in the bottom right corner is identical to the rate in your code (you can find this in the setup function within the sketch).
 
Now we can simplify the code for the purpose of using it with the ModBounce game. 

Because the controller is only being used to move the ball up/down/right/left in a 2D environment, we only the accelerometer data for 2-axis' - X and Y. The example code reads data for accelerometer, gyroscope and temperature. We can delete all lines of code that we don't need, leaving this;

` // MPU-6050 Short Example Sketch
// By Arduino User JohnChi
// August 17, 2014
// Public Domain
#include<Wire.h>
const int MPU_addr=0x68;  // I2C address of the MPU-6050
int16_t AcX,AcY,AcZ,Tmp,GyX,GyY,GyZ;
void setup(){
  Wire.begin();
  Wire.beginTransmission(MPU_addr);
  Wire.write(0x6B);  // PWR_MGMT_1 register
  Wire.write(0);     // set to zero (wakes up the MPU-6050)
  Wire.endTransmission(true);
  Serial.begin(9600);
}
void loop(){
  Wire.beginTransmission(MPU_addr);
  Wire.write(0x3B);  // starting with register 0x3B (ACCEL_XOUT_H)
  Wire.endTransmission(false);
  Wire.requestFrom(MPU_addr,14,true);  // request a total of 14 registers
  AcX=Wire.read()<<8|Wire.read();  // 0x3B (ACCEL_XOUT_H) & 0x3C (ACCEL_XOUT_L)     
  AcY=Wire.read()<<8|Wire.read();  // 0x3D (ACCEL_YOUT_H) & 0x3E (ACCEL_YOUT_L)

  Serial.print("AcX = "); Serial.print(AcX);
  Serial.print(" | AcY = "); Serial.print(AcY);
  delay(333);
}`