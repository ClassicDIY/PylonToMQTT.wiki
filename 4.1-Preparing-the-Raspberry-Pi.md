# The following instructions describe how to setup a Raspberry Pi with the required components to make use of the PylonToMQTT app.

1. Flash the Raspberry Pi OS (32-bit) onto SD card using the Raspberry Pi Imager.
1. Install Docker and IOTstack.
1. Setup and configure the required container using IOTStack

## Raspberry Pi setup

* Flash the Raspberry Pi OS (32-bit) onto SD card using the Raspberry Pi Imager found at [www.raspberrypi.org/software](https://www.raspberrypi.org/software/). 

* For headless setup, SSH can be enabled by placing a file named **ssh** onto the boot partition of the SD card (see [www.raspberrypi.org/documentation/remote-access/ssh](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md))

* install sd card into rpi and power it up.

* Find raspberry pi's IP address on your router and reserve address. (example used in this document is 192.168.0.25, yours will be different)

* log in using **ssh pi@192.168.0.25** (default password is **raspberry**)

* run **sudo raspi-config**

* select **update** then **Finish **when done

* Change the default password using: **passwd** or use passwordless SSH access by copying your public key to rPi (see [www.raspberrypi.org/documentation/remote-access/ssh/](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md)).
 Using powershell on Windows 10, execute: **cat ~/.ssh/id_rsa.pub | ssh pi@192.168.0.25 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'**

## Update the OS
* **sudo apt update**

* **sudo apt upgrade -y** (available on new versions of Pi)

* **sudo reboot**

* login again with **ssh pi@192.168.0.25**

## Setup IOTstack:

The benefit of using IOTStack is that it makes it easy to include other docker images like InfluxDB, Telegraf, Portainer-ce and Grafana.

![Grafana sample](https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/grafana%201.jpg)

Sample grafana dashboard 

![Portainer sample](https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/Portainer.PNG)

Portainer - Container list running on Raspberry PI

`( IOTStack Wiki available at:` [https://sensorsiot.github.io/IOTstack/Getting-Started/](https://sensorsiot.github.io/IOTstack/) )
* cd ~

* **sudo apt install -y git**

* Install IOTstack: **git clone -b old-menu https://github.com/SensorsIot/IOTstack.git ~/IOTstack**

* **cd ~/IOTstack**

* Run IOTStack: **./menu.sh**

![env](https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/OldMenuIOTStack.PNG)

* When you run for the first time you will need to "Install Docker" which will end in a reboot.

`( Note - There are a few bugs with IOTstack install .
  The prompted update shown below sort of messed up my pi.Choose no. 
 │ "Docker version is currently 20.10.5+dfsg1 which is less than 18.2.0
  consider upgrading or you may experience issues. You will not be prompted 
  again......│"
   So don't do that prompted update , for some reason it made my router choose a different IP address for the pi - took me awhile to figure out. 
    Maybe they will get it fixed someday and you won't see that message . note by Larry 11/28/2021 )`

To run docker as non-root user then you need to add it to the docker group.
1. Create the docker group if it does not exist. `sudo groupadd docker`
1. Add your user to the docker group. `sudo usermod -aG docker $USER`
1. Log in to the new docker group (to avoid having to log out / log in again; but if not enough, try to reboot): `newgrp docker`
1. Check if docker can be run without root `docker run hello-world`
1. Reboot if still got error `sudo reboot now`
 
#### Select the other required containers

* run **./menu.sh** and select **Build Stack**

![env](https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/OldMenuIOTStackBuild.PNG)
* Select the following containers to build: 
**Grafana**
**InfluxDB**
**Eclipse-Mosquitto**
**Portainer-ce**
**Telegraf**

* Select **Ok** and hit enter when done.

* run **./menu.sh** and select **Docker Commands** and then **Start stack**.

* You should see the following logs
 ![Build Stack log](https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/IOTStack_BuildStack.PNG)

* exit menu.sh and run **docker ps**

* You should see the following docker containers
 ![Build Stack log](https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/IOTStack_docker_ps.PNG)

#### Setup telegraf:

* **cd ~/IOTstack/volumes/telegraf/**
* **sudo wget -O telegraf.conf https://raw.githubusercontent.com/ClassicDIY/ClassicMQTT/master/code/Python/telegraf.conf**
* **docker container restart telegraf**

#### Setup Portainer-ce: 
_(IOTStack documentation https://sensorsiot.github.io/IOTstack/Containers/Portainer-ce/)_

* Browse **192.168.0.25:9000**

* Create an **admin** User & Password
* Select: **Docker (Manage the local Docker environment)**
* Connect

* Select **Containers** from the Portainer Dashboard and click the logs Quick Actions Icon
![Build Stack log](https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/IOTStack_Containers.PNG)

* If everything works the PylonToMQTT logs should look like the following;
![Build Stack log](https://github.com/ClassicDIY/PylonToMQTT/blob/master/pictures/IOTStack_MQTTLogs.PNG)

#### Setup grafana:
* Browse **192.168.0.25:3000**
* Use admin/admin as the default username/password, set a new password
* Create a new InfluxDB datasource ([Video tutorial](https://youtu.be/BaCugQvhQ00))
* URL: **http://influxdb:8086**
* Database: **mqtt_solar**
* User: **dba**
* Password: **supremo**
* HTTP Method: **GET**
* Save & Test

* Import sample dashboard from https://github.com/ClassicDIY/PylonToMQTT/blob/master/code/Python/grafana_dashboard.json

##  Troubleshooting: Connect to MQTT broker using MQTTfx to see the data PylonToMQTT is publishing.

* Download and install _[MQTT.fx](https://mqttfx.jensd.de/)_

* Connect to the MQTT broker using the Pi's IP and port 1883
![Build Stack log](https://github.com/ClassicDIY/PylonToMQTT/blob/master/pictures/IOTStack_MQTTfxSetup.PNG)

* Subscribe to **PylonToMQTT/#**

* You should see the following messages from PylonToMQTT
![Build Stack log](https://github.com/ClassicDIY/PylonToMQTT/blob/master/pictures/IOTStack_MQTTfxSubscribe.PNG)

