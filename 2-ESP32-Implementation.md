## **Flashing the ESP32**

**Flashing the ESP32 with the PylonToMQTT firmware from a Windows 10 PC**

<p align="center">
<img src=https://github.com/ClassicDIY/SkyeTracker/blob/master/Pictures/ESP32-pinout-mapping.png width=500>
</p>

Connect your ESP32 device to a USB port on your PC.

Download firmware.zip from https://github.com/ClassicDIY/PylonToMQTT/releases and extract the content into your download folder.

go to the extracted folder in your download folder and run flasher.exe.

Press the Flash! button to start the flashing process.   
<p align="center">
    <img src=https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/Flasher1.PNG>    
</p>

You may have to press the 'Boot' button on your ESP32 device to initiate the flashing process (this may not be required on some dev boards).

<p align="center">
    <img src=https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/Flasher3.PNG>    
</p>

Press Setup WIFI and enter your wifi SSID and password

<p align="center">
    <img src=https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/Flasher5.PNG>    
</p>

The flasher tool will launch your default browser with the PylonToMQTT home page.

<p align="center">
    <img src=https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/Flasher6.PNG>    
</p>

<p>
Note: If your are prompted for a username/password when accessing the configuration page, use <b> User: admin Password: PylonToMQTT</b>
</p>

An alternative method of setting the Wifi SSID/Pasword is described in the following [video](https://youtu.be/UizAb0vZQTw)

## **Jakiper RS232 cable & adapter**

DB9 (DTE) to (6 pin) RJ11

* DB9    ->       RJ11 
* pin 2   ->      pin 3
* pin 3   ->      pin 4
* pin 5   ->      pin 5  

pins 1,2,6  no connections on RJ11

<p>
<a href="url"><img src="https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/Jakiper%20RJ11.jpg" align="left" height="600" width="600" ></a>
</p>

<p>
<a href="url"><img src="https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/RS-232_DE-9_Connector_Pinouts.png" align="left" height="200" width="600" ></a>
</p>


![](https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/DCE%20RS232%20Adapter.PNG)

![](https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/RS232_Wiring.png)
