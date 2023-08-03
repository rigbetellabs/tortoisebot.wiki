# Under devlopment 

## 3.1 Loading Raspberry Pi Image on your SD card

If you are already using the SD card provided in the TortoiseBot package, you can skip this step. 
But if you're building your own TortoiseBot, or have managed to screw up the inbuilt OS provided in the TortoiseBot package then you can use this step to load up the Raspberry Pi Image on your SD card. 

Step 1: - [Download ](https://drive.google.com/drive/folders/1DolvF8kghl2Gsx-hII6o5sz88YTQxJYI?usp=sharing) the Raspberry Pi Image 

Step 2: Open the Imager software and you will see a window pop up like below.

Step 3: Click on the choose OS drop-down and navigate to the bottom to find the use custom image from your computer option.

Step 4: Navigate to the location where the image file is downloaded and click open.

Step 5: Now go to the storage option and click on your SD card as shown.

Step 6: Now click on write, wait for a few moments before the OS is loaded to the SD card properly, and then you're good to go.

## 3.2 Configure your SD Card with your Wi-Fi Connection

This step is important so that your TortoiseBot will know your Wi-Fi Name and Password and will connect to it automatically whenever you start it in order to operate. By connecting to Wi-Fi, you can either use SSH communication from your PC's terminal to access the robot and give it commands or directly use [VNC Viewer](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiE97Cbl5zzAhXLxzgGHdx-CQAQFnoECAgQAw&url=https%3A%2F%2Fwww.realvnc.com%2Fen%2Fconnect%2Fdownload%2Fviewer%2F&usg=AOvVaw0UTdY8kQhw7EWigV5-iC08) to have a complete Desktop Experience of TortoiseBot on your PC. 

For this step you will need:

* SD Card
* Card Reader
* A PC with Windows/Mac/Ubuntu OS

Follow along the following steps:

1. Remove the SD Card you got in your Raspberry Pi and put it into the appropriate slot in the USB Card Reader that came with your kit. 

2. Plug the USB Card Reader into your PC. You will see a drive named 'boot'

3. Navigate Into Boot from your Pi SD Card
![You will see a drive named 'boot'](https://github.com/rigbetellabs/tortoisebot_docs/blob/master/imgs/tortoiseBot_setup/001.png)

4. Then, make sure you check the 'View Extensions' as shown in the image
![](https://raw.githubusercontent.com/rigbetellabs/tortoisebot_docs/master/imgs/tortoiseBot_setup/FileExtension.png) 

5. Create a new Text file and name it 'ssh'

![](https://github.com/rigbetellabs/tortoisebot_docs/blob/master/imgs/tortoiseBot_setup/002.png)

![](https://github.com/rigbetellabs/tortoisebot_docs/blob/master/imgs/tortoiseBot_setup/003.png)

6.  Create another new text file and name it 'wpa_supplicant.conf' 

![](https://github.com/rigbetellabs/tortoisebot_docs/blob/master/imgs/tortoiseBot_setup/004.png)

- In this wpa_supplicant.conf text file copy paste the below code and change the WIFI name and Password respectively 

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=IN 
network={
    ssid="RigBetel Labs Guest" # here my SSID(WiFi name) is RigBetelLabs Guest you have to change it to yours
    psk="starsoforion2020" # here my password is starsoforion2020 you have to change it to yours 
}
```
![https://github.com/rigbetellabs/tortoisebot_docs/blob/master/imgs/tortoiseBot_setup/005.png](https://github.com/rigbetellabs/tortoisebot_docs/blob/master/imgs/tortoiseBot_setup/005.png)

- Now place the SD Card back in Raspberry Pi and power up your ROBOT!
## 3.3 Configure Pi with VNC

***
- Use the [Android App to Find IP](https://play.google.com/store/apps/details?id=com.whousemywifi.wifiscanner.networkscanner)
Open the app and Scan the network; the app will capture all the registered devices with your Network

![](https://github.com/rigbetellabs/tortoisebot_docs/blob/master/imgs/tortoiseBot_setup/001.jpeg)

Look for the Raspberry IP address and use it to log into the VNC
 
![](https://github.com/rigbetellabs/tortoisebot_docs/blob/master/imgs/tortoiseBot_setup/002.jpeg)

- Use the [WIFI default gateway](http://192.168.1.1/) Open the Network Section and look for the Raspberry IP Address

![](https://github.com/rigbetellabs/tortoisebot_docs/blob/master/imgs/tortoiseBot_setup/003.jpg)

- Use it to log into the VNC, by first entering the IP of raspberry pi 
- Then enter the username as pi and password as raspberry

![](https://github.com/rigbetellabs/tortoisebot_docs/blob/master/imgs/tortoiseBot_setup/004.jpg)

## 3.4 Configure Master-Slave Communication in Tortoisebot: 

_**Pre-requisites:**_ Must have ROS installed!!

For communication with the **TortoiseBot** we need to establish a **Master-Slave** Communication. This can be done in either of the two ways:
1. Opening the **_.bashrc_** file manually
- Open the **_home directory_** of your Raspberry Pi.
- Press **Ctrl + H** to unhide the files as **_.bashrc_** is a hidden file
- Add the below commands at the end of **_.bashrc_**
```
export ROS_MASTER_URI=http://{ip of TortoiseBot}:11311
export ROS_HOSTNAME={ip of TortoiseBot} 
```
- Please change the {ip of TortoiseBot} section with the IP address of your TortoiseBot found earlier.
- Save and exit the file

2. Or by using a Terminal
- Open a new terminal on your Raspberry Pi.
- Copy the following commands and paste them into the terminal.
- Change the IP address section with your robot's IP and hit enter to execute them. 
```bash
 echo "export ROS_MASTER_URI=http://{ip of TortoiseBot}":11311 >> ~/.bashrc
```
```bash 
echo "export ROS_HOSTNAME={ip of TortoiseBot}" >> ~/.bashrc
```

Once done restart your existing terminals

*** 

# 4. Server PC Setup
## 4.1 Configure Master-Slave Communication on System (Laptop/PC): 

_**Pre-requisites:**_ Must have ROS installed!!

For communication with the **TortoiseBot** we need to establish a **Master-Slave** Communication between TortoiseBot and our system.


### 4.1.1 **For Dual Booted system**

This can be done in either of the two ways:
1. Opening the **_.bashrc_** file manually
- Open the **_home directory_** of your system (Laptop / PC / VM).
- Press **Ctrl + H** to unhide the files as **_.bashrc_** is a hidden file
- Add the below commands at the end of **_.bashrc_**
```
export ROS_MASTER_URI=http://{ip of TortoiseBot}:11311
export ROS_HOSTNAME={ip of System} 
```
- Please change the {ip of TortoiseBot} section with the IP address of your TortoiseBot found earlier.
- And please change the {ip of system} section with the IP address of your Laptop/PC.
- Save and exit the file

2. Or by using a Terminal
- Open a new terminal on your system (Laptop / PC / VM).
- Copy the following commands and paste them into the terminal.
- Change the IP address section with your robot and system's IP appropriately and hit enter to execute them. 
```bash
 echo "export ROS_MASTER_URI=http://{ip of TortoiseBot}":11311 >> ~/.bashrc
```
```bash 
echo "export ROS_HOSTNAME={ip of System}" >> ~/.bashrc
```
Once done restart your existing terminals

### 4.1.2 **For Virtual Machine setup**
If using Virtual Machine image:
- [Download](https://drive.google.com/drive/folders/1D-jwICnHz-bt0atKJ7oDziDb-vxjzIzQ?usp=sharing) this specific pre-setup Virtual machine Image which is zipped and then unzip into a folder on your PC.
- [Download](https://www.vmware.com/in/products/workstation-player/workstation-player-evaluation.html) and open VMware Workstation Player
- Choose '_Open a Virtual Machine_' 
- Select the downloaded '_TortoiseBot by RigBetel Labs.ovf_' file, making sure all the downloaded files are in the same directory from where you open the '.ovf' file.
- **username**: rigbetellabs
- **password**: tortoisebot

*** 

# 5. Running Demos
The interface between TortoiseBot and the system is now created successfully.\
Let's proceed to [Running Demos](https://github.com/rigbetellabs/tortoisebot/wiki/5.-Running-Demos) on the **TortoiseBot** and explore its power!
