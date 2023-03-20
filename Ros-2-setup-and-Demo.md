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
