An alternative to the ESP32, the python implementation of the MQTT publisher allows you to run everything on a Raspberry Pi including home assistant, InfluxDB and Grafana.

# 3.1 Preparing the Raspberry Pi
##  The following instructions describe how to setup a Raspberry Pi with the required components to make use of the PylonToMQTT app.

1. Flash the Raspberry Pi OS (32-bit) onto SD card using the Raspberry Pi Imager.
1. Install Docker and IOTstack.
1. Setup and configure the required container using IOTStack

## Raspberry Pi setup

* Download the Raspberry Pi Imager found at [www.raspberrypi.org/software]

* Erase the SD card using the Raspberry Pi Imager.

* Flash the Raspberry Pi OS (32-bit) onto SD card using the Raspberry Pi Imager. 

* For headless setup, SSH can be enabled by placing a file named **ssh** onto the boot partition of the SD card (see [www.raspberrypi.org/documentation/remote-access/ssh](https://www.raspberrypi.org/documentation/remote-access/ssh/README.md))

* install sd card into rpi and power it up.

* Find raspberry pi's IP address on your router and reserve address. (example used in this document is 192.168.0.25, yours will be different)

* log in using **ssh pi@192.168.0.25** (default password is **raspberry**)

* run `sudo raspi-config`

* select **update** then **Finish **when done

* Change the default password using: **passwd** or use passwordless SSH access by copying your public key to rPi (see [www.raspberrypi.org/documentation/remote-access/ssh/](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md)).
 Using powershell on Windows 10, execute: **cat ~/.ssh/id_rsa.pub | ssh pi@192.168.0.25 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys'**

## Update the OS
* `sudo apt update`

* `sudo apt upgrade -y` (available on new versions of Pi)

* `sudo reboot`

* login again with **ssh pi@192.168.0.25**

## Setup IOTstack:

The benefit of using IOTStack is that it makes it easy to include other docker images like InfluxDB, Telegraf, Portainer-ce and Grafana.

![Grafana sample](https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/grafana%201.jpg)

### Sample grafana dashboard 

![Portainer sample](https://github.com/ClassicDIY/ClassicMQTT/blob/master/pictures/Portainer.PNG)

### Portainer - Container list running on Raspberry PI

Before setting up IOTStack and docker, create a new group called docker and add the current user to the docker group.
1. Create the docker group if it does not exist. `sudo groupadd docker`
1. Add the current user to the docker group. `sudo usermod -aG docker $USER`
1. Log in to the new docker group (to avoid having to log out / log in again; but if not enough, try to reboot): `newgrp docker`

### IOTStack installation:

_( IOTStack Wiki available at:` [https://sensorsiot.github.io/IOTstack/Basic_setup/](https://sensorsiot.github.io/IOTstack/) )_

* `cd ~`

* `sudo apt install -y curl`

* `curl -fsSL https://raw.githubusercontent.com/SensorsIot/IOTstack/master/install.sh | bash`

Required patches;

* `sudo bash -c '[ $(egrep -c "^allowinterfaces eth\*,wlan\*" /etc/dhcpcd.conf) -eq 0 ] && echo "allowinterfaces eth*,wlan*" >> /etc/dhcpcd.conf`

* `echo $(cat /boot/cmdline.txt) cgroup_memory=1 cgroup_enable=memory | sudo tee /boot/cmdline.txt`

* `sudo reboot now`

* login again with **ssh pi@192.168.0.25**

* `cd ~/IOTstack`

* `./menu.sh`

#### Select the other required containers

* select **Build Stack**

* Select the following containers to build using the space bar: 
**grafana**
**influxdb**
**mosquitto**
**portainer-ce**
**telegraf**

* Select enter when done.

* select **Docker Commands** and then **Start stack**.

* You should see the following logs
 ![Build Stack log](https://github.com/ClassicDIY/PylonToMQTT/blob/master/pictures/IOTStack_BuildStack.PNG)

* exit menu.sh and run **docker ps**

* You should see the following docker containers
 ![Build Stack log](https://github.com/ClassicDIY/PylonToMQTT/blob/master/pictures/IOTStack_docker_ps.PNG)

#### Setup telegraf:

* **cp ~/IOTstack/volumes/telegraf/**

* **docker container restart telegraf**

#### Setup Portainer-ce: 
_(IOTStack documentation https://sensorsiot.github.io/IOTstack/Containers/Portainer-ce/)_

* Browse **192.168.0.25:9000**

* Create an **admin** User & Password
* Select: **Docker (Manage the local Docker environment)**
* Connect

* Select **Containers** from the Portainer Dashboard and click the logs Quick Actions Icon
![Build Stack log](https://github.com/ClassicDIY/PylonToMQTT/blob/master/pictures/IOTStack_Containers.PNG)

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

# 3.2 Installing the Python Implementation on the Raspberry Pi
## **Get It**

1. Copy this repository (if you understand git, you can get it that way too)  
    `wget https://github.com/ClassicDIY/PylonToMQTT/archive/refs/heads/main.zip`
2. Extract the zip file:  
    `unzip main.zip`
3. Change directory  
     `cd PylonToMQTT-main/Code/Python/`

When it comes time to run the program, there are parameters that can be set or passed they are:  
**Parameters:**  
```  
--pylon_port </dev/ttyUSB0>     : The USB port on the raspberry pi (default is /dev/ttyUSB0).  
--rack_name <Main>              : The name used to identify the battery rack. 
--mqtt_host <127.0.0.1>         : The IP or URL of the MQTT Broker, defaults to 127.0.0.1 if unspecified.  
--mqtt_port <1883>              : The port to you to connect to the MQTT Broker, defaults to 1883 if unspecified.  
--mqtt_root <PylonToMQTT>       : The root for your MQTT topics, defaults to PylonToMQTT if unspecified.  
--mqtt_user <username>          : The username to access the MQTT Broker (default is no user).  
--mqtt_pass <password>          : The password to access the MQTT Broker (default is no password).
--publish_rate <5>              : The amount of seconds between updates when in wake mode (default is 5 seconds).

```  

## **Run It**

There are several ways to run this program:

1. **Standalone** - must have an MQTT server available and python 3 installed
2. **docker** - must have an MQTT server available and docker installed
3. **docker-compose** - must have docker and docker-compose installed, provides it's own MQTT broker 

### **1. Standalone**

Make sure that you have access to an MQTT broker; either install one on your server or use one of the internet based ones like [Dioty](http://www.dioty.co/). Once you have that setup, make sure that you have a username and password defined, you will need it to both publish data and to get the data once it is published.  

1. Install Python 3.9 or newer and pip. Consult the documentation for your particular computer.
2. Install these libraries: **paho-mqtt**, **pyserial**, **numpy**, **construct** using pip:  
    ```
    pip install pymodbus paho-mqtt numpy construct
    ```   
3. Install or setup access to an MQTT server like [Dioty](http://www.dioty.co/).  Make sure that you have a username and password defined
4. Run the program from the command line where the pylon_to_mqtt.py is located with the proper parameters:  
    ```
    python3 pylon_to_mqtt.py --pylon_port /dev/ttyUSB0 --rack_name Main --mqtt_host <127.0.0.1> --mqtt_root <PylonToMQTT> --mqtt_user <username> --mqtt_pass <password> --publish_rate <5>
    ```

### **2. Using docker**

Using the "Dockerfile" in this directory will allow an image to be built that can run the program. The Dockerfile uses a base image that already includes python and instructions to install the 3 needed libraries so you can skip installing python and pip, but you must install docker.  

1. Install docker on your host - look this up on the web and follow the instructions for your computer.
2. Install or setup access to an MQTT server like [Dioty](http://www.dioty.co/) or mosquitto on your local network
3. Issue the following command to build the docker image in the docker virtual environment (only need to do this once):  
    ```
    docker build -t pylon_to_mqtt .
    ```
    note: the period at the end is required
    
4. Run the docker image and pass the parameters (substituting the correct values for parameter values):  
    ```
    docker run --name pylon_to_mqtt --device=/dev/ttyUSB0:/dev/ttyUSB0  pylon_to_mqtt --pylon_port /dev/ttyUSB0 --mqtt_host <127.0.0.1> --mqtt_port <1883> --mqtt_root <PylonToMQTT> --mqtt_user <username> --mqtt_pass <password>
    ```
5. For example, if your Raspberry Pi is running the mosquitto MQTT broker (with no user/pw) and it's IP address is 192.168.86.23, the docker run command would look similar to this:  
    ```
    docker run --name pylon_to_mqtt --device=/dev/ttyUSB0:/dev/ttyUSB0  pylon_to_mqtt --pylon_port /dev/ttyUSB0 --mqtt_host 192.168.86.23
    ```  


### **3. Using docker-compose**

Use this method if you want to automatically install an MQTT broker (mosquitto) locally and run the program at the same time. This method takes advantage of docker-compose which will build a system that includes both an MQTT service and a service running the classic_mqtt.py script automatically. The definition for these services are in pylon_mqtt_compose.yml. If you are pushing your data to the internet, this may not be the preferred method for you.
Note: if you need to change anything in the yml file or the ".env" file, you need to tell docker-compose to rebuild the images with the command listed in step 4 below.  

1. Install docker and docker-compose on your host - look this up on the web and follow the instructions for your computer.
2. In the pylon_mqtt_compose.yml file, you can set environment variables needed to run the program. Edit the yml to set them to the needed values. They correspond to the parameters for the pylon_to_mqtt.py program. To edit this file on the Raspberry Pi, I like nano.
    ```
      - LOGLEVEL=DEBUG
      - PYLON_PORT=<The URL or IP address of your classic>
      - RACK_NAME=<The port of your classic, usually 502>
      - MQTT_HOST=mosquitto
      - MQTT_PORT=1883
      - MQTT_ROOT=PylonToMQTT
      - MQTT_USER=
      - MQTT_PASS=
    ```
3. Tell docker-compose to download, build and start up the both mosquitto and the script with the following command.
    ```
    docker-compose -f pylon_mqtt_compose.yml up
    ```
4. Only use this if you change anything in pylon_mqtt_compose.yml or Dockerfile after you have already run the command in step 3 above. This tells docker-compose to rebuild and save the images (then use the command in step 3 to run it again):
    ```
    docker-compose -f pylon_mqtt_compose.yml build
    ```





