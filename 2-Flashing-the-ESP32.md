# Flashing the ESP32 with the PylonToMQTT firmware from a Windows 10 PC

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

Reset your ESP32 device once Flashing is successful.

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