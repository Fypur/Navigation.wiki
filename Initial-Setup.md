DONT FORGET TO DO THIS BEFORE PASSING THE PROJECT:
Remove github logins in raspi
Remove raspi ssh key from github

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
```bash
sudo ip link set eth0 up
sudo ip addr add 192.168.137.2/24 dev eth0
```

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