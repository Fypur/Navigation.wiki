There are 3 visualizations that you can run in order to check if the robot is working well. There are all within the visualization ROS2 package.

## Asserv
Visualize the current output of the `encoders` and `control` nodes, by checking for each wheel, graphs for its current RPM and the current PWM command being sent out to the Arduino by the Raspberry Pi. These graphs are updated in real time.
```bash
ros2 run visualization asserv
```

## Lidar
Visualize the Lidar output live, the coordinates displayed are in meters.
```bash
ros2 run visualization lidar
```

## Position/Localization
Visualize the robot's current position in a graph, coordinates are in meters. The current rotation of the robot is displayed in radiants under the graph.
```bash
ros2 run visualization position
```