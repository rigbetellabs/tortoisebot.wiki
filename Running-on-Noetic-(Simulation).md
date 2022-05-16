### Running TortoiseBot on Noetic
### Dependencies: 
```
sudo apt-get install ros-noetic-map-server ros-noetic-move-base ros-noetic-navigation ros-noetic-dwa-local-planner ros-noetic-ira-laser-tools ros-noetic-teleop-twist-keyboard
```

### Install Google-Cartographer
```
sudo apt-get update
sudo apt-get install -y python3-wstool python3-rosdep ninja-build stow
```

After the tools are installed, create a new '_**carto_ws**_' workspace inside your existing ‘_**catkin_ws**_’.
```
mkdir ~/catkin_ws/carto_ws
cd ~/catkin_ws/carto_ws
wstool init src
wstool merge -t src https://raw.githubusercontent.com/cartographer-project/cartographer_ros/master/cartographer_ros.rosinstall
wstool update -t src
```
```
sudo rosdep init
rosdep update
rosdep install --from-paths src --ignore-src --rosdistro=${ROS_DISTRO} -y
```
```
src/cartographer/scripts/install_abseil.sh
```
Run this from carto_ws:
```
catkin_make_isolated --install --use-ninja
```
###  Source both the workspace in the given order:
```
source ~/catkin_ws/devel/setup.bash
source ~/catkin_ws/carto_ws/install_isolated/setup.bash
```
### Demos
- Git Clone The Repo for Noetic
```
git clone -b https://github.com/rigbetellabs/tortoisebot.git
```
- Generating a MAP 
```
roslaunch tortoisebot_gazebo tortoisebot_playground.launch
roslaunch tortoisebot_firmware server_bringup.launch 
roslaunch tortoisebot_slam tortoisebot_slam.launch 
```
- Control the Robot and create the MAP:

Change the'**_tortoisebot_teleop_key.py_**'
```
from this:'#!/usr/bin/env python' 
to this:'#!/usr/bin/env python3'
```
```
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```
- Save the MAP:
```
rosrun map_server map_saver -f ~/map
```