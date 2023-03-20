# Wifi setup on Robot for ros2

#### Add wifi ssid and password in the image file

1) Connect sd card to pc using card reader
2) Navigate to writable /etc/netplan/
3) Open terminal in current location and Edit 50-cloud-init.yaml using below command OR edit in windows
4) 
```
sudo nano 50-cloud-init.yaml
````

````
# This file is generated from information provided by the datasource.  Changes
# to it will not persist across an instance reboot.  To disable cloud-init's
# network configuration capabilities, write a file
# /etc/cloud/cloud.cfg.d/99-disable-network-config.cfg with the following:
# network: {config: disabled}
network:
    ethernets:
        eth0:
            dhcp4: true
            optional: true
    version: 2
    wifis:
        wlan0:
            optional: true
            access-points:
                "ssid_name":
                    password: "psd"
            dhcp4: true

````

4) Add ssid_name ( Your wifi name ) and psd ( password of wifi) of your router
5) Press cntr + s    - to save
6) Press cntr + x    - to exit
7) Detach the card reader

# 1.1 Simulation 

## Gazebo Simulation,Sensor data visualization and Teleoperation

#### 1. Source the ros2 and workspace

#### 2. Simulation and sensor data visualization (run on pc terminal 1)

````
ros2 launch tortoisebot_bringup bringup.launch.py use_sim_time:=True
````
#### 3. Source the ros2 and workspace

#### 4. Teleoperation (run on pc terminal 2)

````
ros2 run teleop_twist_keyboard teleop_twist_keayboard 
````


## Simulation and Navigation in Exploration mode

#####  1. Source the ros2 and workspace (run on pc terminal 1)
 
##### 2. Run the Simulation and Autonomous Navigation in Exploration mode (run on pc terminal 1)

````
ros2 launch tortoisebot_bringup autobringup.launch.py use_sim_time:=True exploration:=True
````

## Simulation and Slam 

#### 1. Source the ros2 and workspace by below command (run on pc terminal 1)
 
#### 2. Start the Gazebo simulation and Slam (run on pc terminal 1)

````
ros2 launch tortoisebot_bringup autobringup.launch.py use_sim_time:=True exploration:=True
````

#### 3. Source the ros2 and workspace (run on pc terminal 2)
 
#### 4. Teleop for Mapping (run on pc terminal 2)
 
````
ros2 run teleop_twist_keyboard teleop_twist_keayboard
````

#### 5. Source the ros2 and workspace (run on pc terminal 3)

#### 6. To save the map (give proper location of map) (run on pc terminal 3)

````
ros2 run nav2_map_server map_saver_cli -f /path_to_map/name_of_map_file.yaml
````
#### 7. Close Everything

#### 8. Source the ros2 and workspace by below command (run on pc terminal 1)
 
#### 9. Passing Map to Navigation (map based navigation) (run on pc terminal 1)

````
ros2 launch tortoisebot_bringup autobringup.launch.py use_sim_time:=True exploration:=False map:=/home/../map_file_name.yaml
````
#### Note
- everytime you open a new terminal,source the terminal for ros2 galactic and the ros2 workspace.

