# **Welcome to the CS-490-5/IoT-Robotics Wiki**<br/>
# **1)Introduction.-**<br/>
For this LAB # 1, our group was conform of 3 students(Luis Usseglio, Tonderia Kambarami, Reed Bader, and Tarik Salay). The Lab assignment is based on Smart IOT system that will have the capability of designing the Weather station and Pulse beat monitoring. In order complete this project you will be required to use pulse sensor, Temperature sensor, Light sensor, UV Sensor, Barometer sensor and the dust sensor. Finally all the sensors data should be visualized in the adafruit dashboard as an alternative visualization for ThingSpeak server.
 
# **2)Objectives.-**<br/>
The main objectives are:<br/>
•Make your own configurations for sensor. The safe limit sensor data will blink the green signal Led while the danger should blink the red LED. Both of the LED’s should be installed with every sensor.<br/>
•All readings should be displayed on the LCD one after the other.<br/>
•If there is an alerting situation “Warning message should be displayed on the LCD screen”. For example if the humidity goes up above 70%, the warning message on the LCD should be “Warning: Take Precautionary measures, the humidity is more than 70% now”.<br/>
•All sensor data should be read in MIT app inventor.<br/>
•If there is an alarming situation you should get a notification on your phone using MIT App inventor.<br/>
•Adafruit Dashboard should have some good visualization.<br/>
•The better the visualizations the better the grade.<br/>
# **3)Approaches/Methods.-**<br/>
For this # 1 lab, we decided to use our old ICPS since this lab was based on all the work we had done in the past in each ICP.

[Source Code Link](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/LAB1/SourceCode/Code.txt)

# **4)Workflow.-**<br/>
Everything was working well until we tried to upload the data to Adafruit, and we got stuck in this part. We spend several days trying to figured a way to upload the data to Adafruit and other frameworks, but we couldn't finish that part. We managed to integrate all the sensors from the past ICPS, and we also created an app to manipulate the data readings in our LCD screen. Our results are shown below.

# **5)Circuit Diagram.-**<br/>
Heartbeat pulse sensor:
<img src="https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP2/Documentation/Diagram.png" width="1700" height="500">

Weather sensors circuit diagrams show below:
![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Temperature.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/DHT22-PinOut_Temperature.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/schematics_2_Dust.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Schemetics_UV.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Sketch_Dust.jpg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/SketchBarometer.jpg)

# **6)Parameters.-**<br/>
None.
# **7)Evaluation.-**<br/>
<br/>**Images of our set up with Adafruit and results in LCD and Serial monitor**<br/><br/>

![](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/LAB1/Documents/AdadfruitPhoto.png)
![](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/LAB1/Documents/LCD.png)
<br/>**Images of our set up and how we connected the Arduino board and the breadboard with the Sensors, cable connections, and resistors can be found below.**<br/><br/>

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Board1.jpeg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Board2.jpeg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Board3.jpeg)

![](https://github.com/luiper79/cs-490-5-Iotrobotics/blob/master/ICP3/Documentation/Board4.jpeg)

**Some photos of our code for the app can be found below and how it looks.**

![](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/LAB1/Documents/app1.png)


![](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/LAB1/Documents/app2.png)


![](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/LAB1/Documents/app3.png)


![](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/LAB1/Documents/app4.jpg)


![](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/LAB1/Documents/app5.jpg)


![](https://github.com/luiper79/CS-490-5-Iot-Robotics/blob/master/LAB1/Documents/app6.png)


# **LAB Video:**<br/>
[![ Adafruit video](https://img.vimeo.com/vi/VID/0.jpg)](https://vimeo.com/367669418)

[![ Bluetooth app video](https://img.vimeo.com/vi/VID/0.jpg)](https://vimeo.com/367669941)

[![ LCD display video](https://img.vimeo.com/vi/VID/0.jpg)](https://vimeo.com/359996588)

# **8)Conclusion.-**<br/>
For this lab, we had some problems with uploading the data to Adafruit, we got a connection, but we couldn't upload the data consistently. Other than that, we manage to put all the sensors together and print the results to an LCD screen and control the views with our app.
