# How to use the project :

You will need for this object 4 main components: 
* an Arduino Uno 
* an accelerometer (GY-87 for this project)
* a pulsesensor ([https://pulsesensor.com/products/pulse-sensor-amped](https://pulsesensor.com/products/pulse-sensor-amped))  
* a NodeMcu Esp8266 ([http://www.nodemcu.com/index_en.html](http://www.nodemcu.com/index_en.html))

Library used: 

* Wire library (#include <Wire.h>) to use I2C with the Arduino
* MPU6050 library (#include<MPU6050.h>) for the accelerometer

for the app 

* Volley : To make HTTP requests and receive JSON format Object
* (Unofficial) ThingSpeakAndroid by Macro Yau : To make charts using ThingSpeak data
