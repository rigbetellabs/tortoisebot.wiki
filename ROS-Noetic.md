# Under Development - you can refer to ros2 setup and demo


# 1.1 Get your Tortoisebot Ready for action

#### Setting up your wifi ssid and password in the image file

1. Insert the SD card into your computer using a card reader.
2. Navigate to the "writable" folder and then to "/etc/netplan/".
3. Open the "50-cloud-init.yaml" file in a text editor.
4. Look for the "wifis" section in the file.
5. Add the following code under the "wifis" section, replacing "ssid_name" with your WiFi name and "psd" with your WiFi password:
````
wlan0:
  optional: true
  access-points:
    "ssid_name":
      password: "psd"
  dhcp4: true
  ````
![TTB IRL](https://github.com/rigbetellabs/tortoisebot_docs/blob/ros2/imgs/tortoiseBot_demo/path_for_wifi_add.png)
![TTB IRL](https://github.com/rigbetellabs/tortoisebot_docs/blob/ros2/imgs/tortoiseBot_demo/wifi_ssid_pass.png)

- #### Example 
![TTB IRL](https://github.com/rigbetellabs/tortoisebot_docs/blob/ros2/imgs/tortoiseBot_demo/wifi_rpi_config.png)

6. Save the file and exit the text editor.
7. Safely eject the SD card from your computer and insert it into the robot.

- #### The above steps will add your WiFi network credentials to the robot's configuration file, allowing it to connect to your WiFi network.