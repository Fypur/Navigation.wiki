The Lidar ROS node acts as a bridge between the official Slamtec ROS node ([rplidar-ros](https://github.com/Slamtec/sllidar_ros2?tab=readme-ov-file)) and the rest of the robot's ROS architecture. It intercepts the messages from the `/scan` topic containing the raw lidar scan, then filters outliers and restricts the measurement range. The Lidar used is the [RPLidar C1 from Slamtec](https://www.slamtec.com/en/c1).

## Prerequisites
 
The C1 ros node must be running in parallel. Either use the launch file `robot_launch.py` or run
 
```bash
ros2 run rplidar_ros rplidar_node \
  --ros-args \
  -p serial_port:=/dev/ttyUSB0 \
  -p serial_baudrate:=460800 \
  -p scan_mode:=DenseBoost \
  -p frame_id:=laser
``` 
---
 
## ROS Parameters
 
The following parameters can be configured at runtime:
 
| Parameter | Type | Default | Description |
|---|---|---|---|
| `min_distance` | `float` | `0.05 m` | Minimum valid measurement distance |
| `max_distance` | `float` | `6.0 m` | Maximum valid measurement distance |
| `obstacle_range` | `float` | `0.5 m` | Distance threshold for publishing to `/robot/lidar_obstacles` |
 
---
 
## Raw Lidar Output

The raw lidar output is a message of type LaserScan. The params we're interested in are `angle_min`, `angle_max` and `angle_increment` for the angle, and `ranges` for the distances. The C1 lidar always does a full spin before sending a message so you can expect `angle_min` and `angle_max` to always be equal to -3.14 and 3.14 respectively. Therefore all values in the list of distances `ranges` are for all the angles between -3.14 and 3.14 with a step of `angle_increment` (which is about 0.08 rad). The distances in `ranges` are measured in meters, all angle values are in radiants.

## Visualizer

You can visualize the Lidar output using
```bash
ros2 run simulation lidar_visualizer
``` 