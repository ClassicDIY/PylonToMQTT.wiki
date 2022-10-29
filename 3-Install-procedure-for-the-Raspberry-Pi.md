The python implementation of PylonToMQTT allows you to run everything on a Raspberry Pi including mosquitto, telegraf, InfluxDB and Grafana.

* PylonToMQTT: Reads serial data from the battery console port and publishes the results to an MQTT Broker.
* Mosquitto: MQTT broker
* Telegraf: MQTT subscriber that sends data to InfluXDB
* InfluxDB: Time series database used by Grafana
* Grafana: Graphical interface.

If you simply want to add PylonToMQTT to an existing Raspberry Pi setup that already has the above containers, perform the steps in section 3.2. 

# 3.1 Full installation on a Raspberry Pi using IOTStack.

The following instructions describe how to setup a Raspberry Pi with the required components to make use of the PylonToMQTT app.  

* Flash and update the Raspberry Pi.
* Setup IOTstack.
* Setup and configure the required container using IOTStack
* Install pylon_to_mqtt either natively or in a container.

## Raspberry Pi setup

1. Download the Raspberry Pi Imager found at [https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/)

1. Erase the SD card using the Raspberry Pi Imager.

1. Select the Raspberry Pi OS (32-bit) or the Raspberry Pi OS Lite (32-bit, no desktop).

1. Press the gear icon and set the hostname to `battery`, enable SSH with password authentication, or public key (see note 1 below), set the password for the `pi` username.

1. Flash the image onto a A2 32g SD card. 

1. Install sd card into rpi and power it up.

1. After a couple of minutes, log in using **ssh pi@battery.local** (password from step 4) (see note 2)

1. run `sudo raspi-config`

1. select **update** then **Finish **when done (might reboot depending on the update)

* note 1: to use passwordless SSH access copy your public key to the _Set authorized_keys for 'pi':_ (see [www.raspberrypi.org/documentation/remote-access/ssh/](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md)).

* note2: if you have previously connected to your pi using ssh with a different image, you may need to delete the entry in your %HOMEPATH%\.ssh\known_hosts file that refers to your pi's IP address. From the command prompt on windows, run: `notepad %HOMEPATH%\.ssh\known_hosts` delete the line with your pi's IP or with the battery.local hostname.

## Update the OS
* `sudo apt update`

* `sudo apt upgrade -y`

* `sudo reboot now`

* login again with **ssh pi@battery.local**

## Setup IOTstack:

The benefit of using IOTStack is that it makes it easy to include other docker images like InfluxDB, Telegraf, Portainer-ce and Grafana.  


Before setting up IOTStack and docker, create a new group called docker and add the current user to the docker group.
1. Create the docker group if it does not exist. 
   ``` 
   sudo groupadd docker 
   ```
1. Add the current user to the docker group. 
   ```
   sudo usermod -aG docker $USER
   ```
1. Log in to the new docker group (to avoid having to log out / log in again; but if not enough, try to reboot): 
   ```
   newgrp docker
   ```

### IOTStack installation:

* _( IOTStack Wiki available at:` [https://sensorsiot.github.io/IOTstack/Basic_setup/](https://sensorsiot.github.io/IOTstack/) )_

   ```
   cd ~
   sudo apt install -y curl
   ```

   ```
   curl -fsSL https://raw.githubusercontent.com/SensorsIot/IOTstack/master/install.sh | bash
   ```
   _say yes to everything_

* Required patches;

   ```
   sudo bash -c '[ $(egrep -c "^allowinterfaces eth\*,wlan\*" /etc/dhcpcd.conf) -eq 0 ] && echo "allowinterfaces eth*,wlan*" >> /etc/dhcpcd.conf'  
   ```

   ```
   echo $(cat /boot/cmdline.txt) cgroup_memory=1 cgroup_enable=memory | sudo tee /boot/cmdline.txt
   ```

   ```
   sudo reboot now
   ```

* login again with **ssh pi@battery.local**

### Get PylonToMQTT:

1. Download the code from github
   ```
   cd ~
   wget https://github.com/ClassicDIY/PylonToMQTT/archive/refs/heads/main.zip
   ```
2. Extract the zip file: 
   ``` 
   unzip main.zip
   ```
3. Copy the compose-override.yml file to IOTStack
   ```
   cp ~/PylonToMQTT-main/Code/Python/compose-override.yml ~/IOTstack
   ```
### Run IOTStack to create the containers:

   ```
   cd ~/IOTstack
   ```

   ```
   ./menu.sh
   ```

#### Select the other required containers

* select **Build Stack**

* Select the following containers to build using the space bar: 
**grafana**
**influxdb**
**mosquitto**
**portainer-ce**
**telegraf**

* Press enter when done.

* select **Docker Commands** and then **Start stack**.

* You should see the following logs
 ![Build Stack log](https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/IOTStack_BuildStack.PNG)

* exit menu.sh and run `docker ps`

* You should see the following docker containers
 ![Build Stack log](https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/IOTStack_docker_ps.PNG)

# 3.2 Adding PylonToMQTT to an existing setup.  

Skip this section if you have performed the full installation in section 3.1.

## **Get PylonToMQTT **

1. Copy this repository (if you understand git, you can get it that way too)  
   ```
   cd ~
   wget https://github.com/ClassicDIY/PylonToMQTT/archive/refs/heads/main.zip
   ```
2. Extract the zip file: 
   ``` 
   unzip main.zip
   ```
3. Change directory  
   ```
   cd PylonToMQTT-main/Code/Python/
   ```

## **Run It**

There are several ways to run this program:

1. **Standalone** - must have an MQTT broker available and python 3 installed
2. **docker** - must have an MQTT broker available and docker installed  

* If you have done the steps from _3.1 Preparing the Raspberry Pi_ then you have the broker and docker installed, continue with **2. Using docker**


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
 

### **1. Standalone**

Make sure that you have access to an MQTT broker; either install one on your server or use one of the internet based ones like [Dioty](http://www.dioty.co/). Once you have that setup, make sure that you have a username and password defined, you will need it to both publish data and to get the data once it is published.  

1. To verify that you have Python 3 installed run `python --version`. 
2. Install these libraries: **paho-mqtt**, **pyserial**, **construct** using pip:  
    ```
    pip install pyserial paho-mqtt construct
    ```   
3. Run the program from the command line where the pylon_to_mqtt.py is located with the proper parameters:  
    ```
    cd ~/PylonToMQTT-main/Code/Python
    python3 pylon_to_mqtt.py --pylon_port /dev/ttyUSB0 --baud_rate 9600 --rack_name Main --mqtt_host <127.0.0.1> --mqtt_root <PylonToMQTT> --mqtt_user <username> --mqtt_pass <password> --publish_rate <5>
    ```

### **2. Using docker**

Using the "Dockerfile" in the ~/PylonToMQTT-main/Code/Python directory will allow an image to be built that can run the program. The Dockerfile uses a base image that already includes python and instructions to install the 4 needed libraries.  

* Issue the following command to build the docker image in the docker virtual environment (only need to do this once):  
    ```
    cd ~/PylonToMQTT-main/Code/Python
    docker build -t pylon_to_mqtt .
    ```
    note: the period at the end is required
    
There are a number of parameters that may be set for the docker run command:  

_docker run --name pylon_to_mqtt --device=/dev/ttyUSB0:/dev/ttyUSB0  pylon_to_mqtt --pylon_port /dev/ttyUSB0 --baud_rate 9600 --rack_name Main --mqtt_host 127.0.0.1 --mqtt_port 1883 --mqtt_root PylonToMQTT --mqtt_user mqttuser --mqtt_pass mqttpassword --publish_rate 5_

### Docker run examples:

1. If your Raspberry Pi is running the mosquitto MQTT broker (with no user/pw) and the broker's IP address is 192.168.86.23, the docker run command would look similar to this:  
    ```
    docker run -d --name pylon_to_mqtt --device=/dev/ttyUSB0:/dev/ttyUSB0  pylon_to_mqtt --pylon_port /dev/ttyUSB0 --mqtt_host 192.168.86.23
    ``` 
1.  If you setup mosquitto using IOTStack from _3.1 Preparing the Raspberry Pi_ then you can specify the network and set the mqtt_host to the broker container name (mosquitto), the docker run command would look similar to this:  
    ```
    docker run -d --restart unless-stopped --name pylon_to_mqtt --device=/dev/ttyUSB0:/dev/ttyUSB0 --network iotstack_default pylon_to_mqtt --pylon_port /dev/ttyUSB0 --mqtt_host mosquitto
    ``` 
 
If you get an error and need to re-run the docker run command, you may need to remove the old one. Use the following command.

   ```
   docker container prune
   ```

# 3.3 Setup telegraf:

   ```
   sudo cp ~/PylonToMQTT-main/Code/Python/telegraf.conf ~/IOTstack/volumes/telegraf/
   ```

   ```
   docker container restart telegraf
   ```

# 3.4 Access Portainer-ce: 
_(IOTStack documentation https://sensorsiot.github.io/IOTstack/Containers/Portainer-ce/)_

   ```
   docker container restart portainer-ce
   ```

* Browse [battery.local:9000](http://battery.local:9000/)

* Create an **admin** User & Password
* Select: **Docker (Manage the local Docker environment)**
* Connect

* Select **Containers** from the Portainer Dashboard and click the logs Quick Actions Icon
![Build Stack log](https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/IOTStack_Containers.PNG)

* If everything works the PylonToMQTT logs should look like the following;
![Build Stack log](https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/IOTStack_MQTTLogs.PNG)

# 3.5 Setup grafana:
* Browse [battery.local:3000](http://battery.local:3000)
* Use admin/admin as the default username/password, set a new password
* Create a new InfluxDB datasource ([Video tutorial](https://youtu.be/BaCugQvhQ00))
* URL: **http://influxdb:8086**
* Database: **mqtt_pylon**
* User: **dba**
* Password: **supremo**
* HTTP Method: **GET**
* Save & Test

* Import sample dashboard from https://github.com/ClassicDIY/PylonToMQTT/blob/main/grafana_dashboard.json

# 3.6 Troubleshooting: 

* Connect to MQTT broker using MQTTfx to see the data PylonToMQTT is publishing.

* Download and install _[MQTT.fx](https://mqttfx.jensd.de/)_

* Connect to the MQTT broker using _battery.local_ (or the Pi's IP) and the port 1883
![Build Stack log](https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/IOTStack_MQTTfxSetup.PNG)

* Subscribe to **PylonToMQTT/#**

* You should see the following messages from PylonToMQTT
![Build Stack log](https://github.com/ClassicDIY/PylonToMQTT/blob/main/Pictures/IOTStack_MQTTfxSubscribe.PNG)








