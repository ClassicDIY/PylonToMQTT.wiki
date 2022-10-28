# 3.3 Using the pre-configured SD card image.

### On a windows 10 PC;
* download and install balenaEtcher from [https://www.balena.io/etcher/](https://www.balena.io/etcher/)
* Insert a empty SD card.
* Run balenaEtcher and select download from url
* enter https://github.com/ClassicDIY/PylonToMQTT/releases/download/<>\rpi3.img.xz or 
* select the target SD card and Flash!
* When complete, eject the SD card and insert it into your raspberry Pi.

### Raspberry Pi setup
* Power up the Pi, after a minute you can use putty or window terminal to ssh to the pi using 
* _note: if you have previously connected to your pi using ssh with a different image, you may need to delete the entry in your C:\Users\<name>\ssh\known_hosts that refers to your pi's IP address_
* `ssh pi@battery.local` (password is: raspberry)
* run `sudo raspi-config` select '8 Update" then select "6 Advanced Options" then "A1 Expand Filesystem" "back" and "Finish"
## Update the OS
* `sudo apt update`

* `sudo apt upgrade -y` 

* `sudo reboot now`

* login again with `ssh pi@battery.local`