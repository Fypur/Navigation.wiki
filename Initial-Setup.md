## If you Just want to use the stupid robot

You don't need to install anything !

In order to run everything, you need to ssh on the raspberry pi. This means opening a terminal running on the pi remotely on your own computer. This means whatever you type in this terminal won't be executed on your computer but on the pi. In order to do that, you need a connection to the raspberry pi.

### Connecting to the Pi

#### Through wifi
If you already are connected to a wifi you know the raspberry pi is connected to, you can skip this section.

Connect the pi to a keyboard and a screen using an hdmi cable. Power it on by just plugging it in with the sd card inserted. You should see a green LED lighting up. Once everything is booted up you should see a terminal open. The pi is running Ubuntu server in order to run everything. Run these commands to connect to a new wifi (most of the time you want this being a hotspot on your phone !)

TODO: Connecting the pi to a new wifi

Once the pi is connected through wifi, the only thing you need to do is to find its ip. You can do that by
- Either your computer is on linux and you can run
```bash 
nmap -sn 192.168.0.1
```
- Or your wifi is your phone hotspot, you can install the app `Net Analyzer` then go to LAN Scan, and after deactivating your wifi and 5G/4G, you can run a LAN Scan. One of the ips that shows up should be the ip of your raspberry pi. For example, on Fares' hotspot, this is most of the time `10.150.103.44`.

#### Through ethernet

If you want to connect the pi using ethernet directly to your computer because the wifi connection is too slow (laggy ssh is hell), you first need a wifi connection to ssh to the pi (or just plug it into a screen). Once you have a terminal open on the pi, run 

```bash
sudo ip link set eth0 up #Force the ethernet port to wake up
sudo ip addr add 192.168.137.2/24 dev eth0 #Forcefully give it the IP 192.168.137.2
```

This is kinda janky but will work. The ip you'll be using in the next section will be `192.168.137.2` rather than the ip you found through wifi.

For the heads up, the pi cannot connect to eduroam because it has high security (WPA2 - Enterprise).

### Running the robot



## You want to develop on ROS2

You either need Linux (running Ubuntu is recommended !) or WSL2. Look up online how to install WSL2 with Ubuntu. Then install ROS2 on it using 

DONT FORGET TO DO THIS BEFORE PASSING THE PROJECT:
- Remove github logins in raspi
- Remove raspi ssh key from github

ROS2 is supported on Ubuntu.
If on Windows : Install WSL2 with ubuntu
Install WSL2 extension for vscode
Install ROS2
read the ROS2 docs

To work using visual studio code : go to `Navigation/robot_ws`,
(after having built for the first time) `source install/setup.py`
then use code .
This will make it so that you have the compiled messages (in python) into your workspace.

You can work with ros2 !

To work with the raspi:
Turn on the ethernet port and give an ip to raspi for ssh


then
```bash
ssh navigation@192.168.137.2
```
the password of the raspi is : `navigation`


In order to send messages from WSL -> raspi and raspi -> WSL,
Match your ROS_DOMAIN_ID: Make sure both devices are operating on the same domain.
```bash
export ROS_DOMAIN_ID=0 # Or whatever number you prefer, just keep it identical
```
you need to deactivate your firewall for ros messages by running in a windows admin powershell
```bash
New-NetFirewallRule -DisplayName "ROS2 Discovery" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 7400-7500
```