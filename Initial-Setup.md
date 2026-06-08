# If you Just want to use the stupid robot

You don't need to install anything !

In order to run everything, you need to ssh on the raspberry pi. This means opening a terminal running on the pi remotely on your own computer. This means whatever you type in this terminal won't be executed on your computer but on the pi. In order to do that, you need a connection to the raspberry pi.

## Connecting the pi and Finding the pi's ip

### Through wifi
If you already are connected to a wifi you know the raspberry pi is connected to, you can skip this section.

Connect the pi to a keyboard and a screen using an hdmi cable. Power it on by just plugging it in with the sd card inserted. You should see a green LED lighting up. Once everything is booted up you should see a terminal open. The pi is running Ubuntu server in order to run everything. Run these commands to connect to a new wifi (most of the time you want this being a hotspot on your phone !). You can't connect the pi to eduroam (and it's a bad idea anyways since finding the ip would be real annoying).

TODO: Connecting the pi to a new wifi

Once the pi is connected through wifi, the only thing you need to do is to find its ip. You can do that by
- Either you plug the pi into a screen and type ip addr, then look at the wlan0 line and get the ipv4 of the pi. Now you got its ip adress. The problem with this is that plugging the pi into a screen takes forever and is annoying.
- Another option we haven't tested much is : your computer is on linux and you can run
```bash 
nmap -sn 192.168.0.1
```
- Most of the time : Tour wifi is your phone hotspot, you can install the app `Net Analyzer` then go to LAN Scan, and after deactivating your wifi and 5G/4G, you can press play to run a LAN Scan. One of the ips that shows up should be the ip of your raspberry pi.

## Connecting to the pi

Once you've connected the pi to wifi and found its ip, you can ssh to it by connecting to the same wifi as the pi on your computer and running
```bash
ssh navigation@<the_ip_you_found>
```
so for example, if I found the ip `10.150.103.44`
```bash
ssh navigation@10.150.103.44
```
ssh will ask you for a password, it is `navigation`.

## Running the robot

If you only want to run the robot, you need to ssh to the pi then run this
```bash
cd Navigation/robot_ws # go to the ros2 workspace
source install/setup.bash # ros2 setup (gives you access to the ros2 command)
ros2 launch robot robot_launch.py # launch the robot !
```

After running this, the robot will be operational. In order to control it through the console, on another ssh terminal, run
```bash
cd Navigation/robot_ws
source install/setup.bash
ros2 run robot console # run the console node
```

then within the same terminal, you can type commands to run the robot, such as
```bash
help
setrpm 120
setpwm 120
automatic 1.0 0.0
# and so on...
```

The help command will tell you all that you need to know about which commands do what !

## Update from the git repo

```bash
cd Navigation # cd to the git repo
git pull # pull from origin
```

# You want to develop on ROS2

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