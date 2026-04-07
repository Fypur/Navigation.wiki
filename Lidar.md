# Lidar Node — RPLidar C1
 
This node acts as a bridge between the official Slamtec driver ([rplidar-ros](https://github.com/Slamtec/sllidar_ros2?tab=readme-ov-file)) and the rest of the robot's ROS architecture.
 
---
## Overview
This node is responsible for processing raw laser scan data from the RPLidar C1. It filters outliers, restricts the measurement range, and detects nearby obstacles to trigger safety behaviors (such as an emergency stop).

---

 ## Dependencies

Before building or running this node, ensure all required ROS 2 dependencies are installed. Navigate to the root of your workspace (e.g., `~/robot_ws`) and run:

```bash
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```
---

## Prerequisites
 
The C1 driver must be running in parallel:
 
```bash
ros2 run rplidar_ros rplidar_node \
  --ros-args \
  -p serial_port:=/dev/ttyUSB0 \
  -p serial_baudrate:=460800 \
  -p scan_mode:=DenseBoost \
  -p frame_id:=laser
```
 
Alternatively, use the `robot_launch.py` launch file.
 
---
 
## ROS Parameters
 
The following parameters can be configured at runtime:
 
| Parameter | Type | Default | Description |
|---|---|---|---|
| `min_distance` | `float` | `0.05 m` | Minimum valid measurement distance |
| `max_distance` | `float` | `6.0 m` | Maximum valid measurement distance |
| `obstacle_range` | `float` | `0.5 m` | Distance threshold for publishing to `/robot/lidar_obstacles` |
 
---
 
## Lidar Output
 
### Data Types
 
Each scan point exposes the following fields:
 
| Field | Type | Description |
|---|---|---|
| **Distance** | `float` (mm) | Distance measured between the rotating LIDAR body and the nearest obstacle |
| **Angle** | `float` (0–360°) | Direction angle relative to the LIDAR's orientation |
| **Start Signal** | `bool` | Flag indicating the start of a new scan revolution |
| **Checksum** | — | Data integrity check value |
 
### Data Stream Format
 
Points are streamed sequentially. The `Start Signal` flag is set to `1` on the first point of each new revolution:
 
```
|0|(d[n-1], θ[n-1])  |0|(d[n], θ[n])  |1|(d[0], θ[0])  |0|(d[1], θ[1])  ...
                                         ↑
                                    New revolution flag
```
 
> **Legend:** `|0|` / `|1|` = Start Signal value — `d` = distance (mm) — `θ` = angle (degrees)
 