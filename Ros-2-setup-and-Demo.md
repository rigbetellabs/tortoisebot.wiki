# 1.1 Wifi setup on Robot for ros2

#### Add wifi ssid and password in the image file

1) Connect sd card to pc using card reader
2) Navigate to writable /etc/netplan/
3) Open terminal in current location and Edit 50-cloud-init.yaml using below command OR edit in windows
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

# 1.2 Simulation 

## Gazebo Simulation,Sensor data visualization and Teleoperation

#### 1. Source the ros2 and workspace

#### 2. Simulation and sensor data visualization (run on pc terminal 1)

````
ros2 launch tortoisebot_bringup bringup.launch.py use_sim_time:=True
````
![Gazebo and Rviz ](https://github.com/rigbetellabs/tortoisebot_docs/blob/ros2/imgs/tortoiseBot_demo/sim_world_rviz.jpeg)

#### 3. Source the ros2 and workspace

#### 4. Teleoperation (run on pc terminal 2)

````
ros2 run teleop_twist_keyboard teleop_twist_keayboard 
````


## Simulation and Navigation in Exploration mode

####  1. Source the ros2 and workspace (run on pc terminal 1)
 
#### 2. Run the Simulation and Autonomous Navigation in Exploration mode (run on pc terminal 1)

````
ros2 launch tortoisebot_bringup autobringup.launch.py use_sim_time:=True exploration:=True
````
![Gazebo n Rviz Giving a Goal](https://github.com/rigbetellabs/tortoisebot_docs/blob/ros2/imgs/tortoiseBot_demo/giving_a_goal.jpeg)

## Simulation and Slam 

#### 1. Source the ros2 and workspace by the below command (run on pc terminal 1)
 
#### 2. Start the Gazebo simulation and Slam (run on pc terminal 1)

````
ros2 launch tortoisebot_bringup autobringup.launch.py use_sim_time:=True exploration:=True
````
![Exploration Sim Rviz and Gazebo](https://github.com/rigbetellabs/tortoisebot_docs/blob/ros2/imgs/tortoiseBot_demo/sensor_viz.jpeg)

#### 3. Source the ros2 and workspace (run on pc terminal 2)
 
#### 4. Teleop for Mapping (run on pc terminal 2)
 
````
ros2 run teleop_twist_keyboard teleop_twist_keayboard
````

#### 5. Source the ros2 and workspace (run on pc terminal 3)

#### 6. To save the map (give the proper location of the map) (run on pc terminal 3)

````
ros2 run nav2_map_server map_saver_cli -f /path_to_map/name_of_map_file.yaml
````
#### 7. Close Everything

#### 8. Source the ros2 and workspace by the below command (run on pc terminal 1)
 
#### 9. Passing Map to Navigation (map-based navigation) (run on pc terminal 1)

````
ros2 launch tortoisebot_bringup autobringup.launch.py use_sim_time:=True exploration:=False map:=/home/../map_file_name.yaml
````
#### Note
- everytime you open a new terminal,source the terminal for ros2 galactic and the ros2 workspace.


# 1.3 Real Robot

#### Obtain the IP from the app as given in the tortoisebot setup document

![https://github.com/rigbetellabs/tortoisebot_docs/blob/master/imgs/tortoiseBot_setup/001.jpeg](https://github.com/rigbetellabs/tortoisebot_docs/blob/master/imgs/tortoiseBot_setup/001.jpeg)

#### Use the below command to connect with the real robot ( run on pc terminal 1)

````
ssh tortoisebot@192.168.0.120
````
password - raspberry

![Rpi-ipaddress](https://github.com/rigbetellabs/tortoisebot_docs/blob/ros2/imgs/tortoiseBot_demo/rpi_ip.jpeg)

## Real Robot and sensor data visualization

#### 1. To source, the ros2 and workspace run the below command ( run on robot terminal 1 )

````
galactic
````
#### 2. Real robot and sensor data visualization and differential run ( run on robot terminal 1 )

````
ros2 launch tortoisebot_bringup bringup.launch.py use_sim_time:=False
````
![TTB IRL](https://github.com/rigbetellabs/tortoisebot_docs/blob/ros2/imgs/tortoiseBot_demo/irl_robot_00.jpeg)
#### 3. Source the ros2 and workspace  ( run on pc terminal 1)
 
#### 4. Teleoperation (run on pc terminal 1)

````
ros2 run teleop_twist_keyboard teleop_twist_keayboard
````
##### or

````
ros2 run tortoisebot_control teleop_twist_keayboard
````


#### 5. Source the ros2 and workspace ( run on pc terminal 2 )

#### 6. To view sensor data ( run on pc terminal 2)

````
ros2 launch tortoisebot_description rviz.launch.py 
````
![Robot IRL VIZ](https://github.com/rigbetellabs/tortoisebot_docs/blob/ros2/imgs/tortoiseBot_demo/irl_robot_viz.jpeg)

## Real robot and Navigation in Exploration mode 

#### 1. To source the ros2 and workspace run the command ( run on robot terminal 1 )

```
galactic
````
#### 2. Real robot navigation in exploration mode  (run on robot terminal 1 )

````
ros2 launch tortoisebot_bringup autobringup.launch.py use_sim_time:=False exploration:=True
````
#### 3. Source the ros2 and workspace (run on pc terminal 1 )

#### 4. To view sensor data (on pc terminal 1)  ## autonomous navigation in exploration mode you can give goal from rviz

````
ros2 launch tortoisebot_description rviz.launch.py 
````
![TTB View Sensor Data](https://github.com/rigbetellabs/tortoisebot_docs/blob/ros2/imgs/tortoiseBot_demo/irl_viz_02.jpeg)

## Real Robot and Slam 

#### 1. To source the ros2 and workspace run the below command (run on robot terminal 1 )

````
galactic
````

#### 2. Start the real robot sensors and slam ( run on robot terminal 1 )

````
ros2 launch tortoisebot_bringup autobringup.launch.py use_sim_time:=False exploration:=True
````

#### 3. Source the ros2 and workspace ( on pc terminal 1 )

#### 4. To view sensor data ( run on pc terminal 1 ) 

````
ros2 launch tortoisebot_description rviz.launch.py 
````

#### 5. Source the ros2 and workspace ( on pc terminal 2 )

#### 6. Teleop for mapping (run on pc terminal 2 ) 

````
ros2 run teleop_twist_keyboard teleop_twist_keayboard
````


#### 7. To source the ros2 and workspace run the command ( run on robot terminal 2 )

````
galactic
````

#### 8. To save the map ( on robot terminal 2 )

````
ros2 run nav2_map_server map_saver_cli -f /path_to_map/name_of_map_file.yaml
````

#### 9. Close everything ( from robot terminal and pc terminal)

#### 10. Passing map to navigation (map based navigation) ( on robot terminal 1 )

````
ros2 launch tortoisebot_bringup autobringup.launch.py use_sim_time:=False exploration:=False map:=/home/../map_file_name.yaml
````

#### 11. To view sensor data and navigation ( on pc terminal 1 ) 

````
ros2 launch tortoisebot_description rviz.launch.py 
````
