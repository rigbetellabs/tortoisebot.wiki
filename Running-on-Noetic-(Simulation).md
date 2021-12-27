### Running TortoiseBot on Noetic
- Dependencies: 
`sudo apt-get install ros-noetic-map-server ros-noetic-move-base ros-noetic-navigation ros-noetic-dwa-local-planner ros-noetic-ira-laser-tools`

### Install Google-Cartographer
`sudo apt-get update
sudo apt-get install -y python3-wstool python3-rosdep ninja-build stow`

After the tools are installed, create a new '_**carto_ws**_' workspace inside your existing ‘_**catkin_ws**_’.

`mkdir ~/carto_ws
cd ~/carto_ws
wstool init src
wstool merge -t src https://raw.githubusercontent.com/cartographer-project/cartographer_ros/master/cartographer_ros.rosinstall
wstool update -t src`