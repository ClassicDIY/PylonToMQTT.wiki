# Flashing the ESP32 with the PylonToMQTT firmware

<p align="center">
<img src=https://github.com/ClassicDIY/SkyeTracker/blob/master/Pictures/ESP32-pinout-mapping.png width=500>
</p>

Connect your ESP32 device to a USB port on your PC.

Download firmware.bin and flasher.exe from https://github.com/ClassicDIY/PylonToMQTT/releases

go to the download folder and run flasher.exe

Press the Flash! button to start the flashing process.   
<p align="center">
    <img src=https://github.com/ClassicDIY/PylonToMQTT/blob/master/Pictures/Flasher1.PNG>    
</p>

Press the 'Boot' button on your ESP32 device to initiate the flashing process (this may not be required on some dev boards).
<p align="center">
    <img src=https://github.com/ClassicDIY/PylonToMQTT/blob/master/Pictures/BeginFlash.PNG>    
</p>
<p align="center">
    <img src=https://github.com/ClassicDIY/PylonToMQTT/blob/master/Pictures/Flasher2.PNG>    
</p>
<p align="center">
    <img src=https://github.com/ClassicDIY/PylonToMQTT/blob/master/Pictures/Flasher3.PNG>    
</p>

Reset your ESP32 device once Flashing is successful.

<p align="center">
    <img src=https://github.com/ClassicDIY/PylonToMQTT/blob/master/Pictures/Flasher4.PNG>    
</p>

Press Setup WIFI and enter your wifi SSID and password

<p align="center">
    <img src=https://github.com/ClassicDIY/PylonToMQTT/blob/master/Pictures/Flasher5.PNG>    
</p>

The flasher tool will launch your default browser with the PylonToMQTT home page.

<p align="center">
    <img src=https://github.com/ClassicDIY/PylonToMQTT/blob/master/Pictures/Flasher6.PNG>    
</p>

<p>
Note: If your are prompted for a username/password when accessing the configuration page, use <b> User: admin Password: PylonToMQTT</b>
</p>

An alternative method of setting the Wifi SSID/Pasword is described in the following [video](https://youtu.be/UizAb0vZQTw)