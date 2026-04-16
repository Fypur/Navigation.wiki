ROS2 is supported on Ubuntu.
If on Windows : Install WSL2 with ubuntu
Install WSL2 extension for vscode
Install ROS2
read the ROS2 docs

To work using visual studio code : go to Navigation/robot_ws,
(after having built for the first time) source install/setup.py
then use code .
This will make it so that you have the compiled messages (in python) into your workspace.

You can work with ros2 !

Give an ip to raspi for ssh
sudo ip addr add 192.168.137.2/24 dev eth0

then
ssh navigation@192.168.137.2

the password of the raspi is : "navigation"