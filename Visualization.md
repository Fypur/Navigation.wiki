There are 3 visualizations that you can run in order to check if the robot is working well. There are all within the visualization ROS2 package.

## Asserv
Visualize the current output of the `encoders` and `control` nodes, by checking for each wheel, graphs for its current RPM and the current PWM command being sent out to the Arduino by the Raspberry Pi. These graphs are updated in real time.
```bash
ros2 run visualization asserv
```
<img width="603" height="415" alt="asserv_visu" src="https://github.com/user-attachments/assets/80a09ab7-ab3e-4276-b589-615da96751b1" />


## Lidar
Visualize the Lidar output live, the coordinates displayed are in meters.
```bash
ros2 run visualization lidar
```
<img width="405" height="416" alt="lidar_visu" src="https://github.com/user-attachments/assets/2d79e571-2d40-4925-9fce-1b90930feabb" />

## Position/Localization
Visualize the robot's current position in a graph, coordinates are in meters. The current rotation of the robot is displayed in radiants under the graph.
```bash
ros2 run visualization position
```
<img width="408" height="480" alt="pos_visu" src="https://github.com/user-attachments/assets/156c8582-c609-48e8-bc3f-19efb05ef279" />
