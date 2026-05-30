## 1. General Description
The Lidar ROS node acts as a bridge between the official Slamtec ROS node ([rplidar-ros](https://github.com/Slamtec/sllidar_ros2?tab=readme-ov-file)) and the rest of the robot's ROS architecture. It intercepts the messages from the `/scan` topic containing the raw lidar scan, then filters outliers and restricts the measurement range. The Lidar used is the [RPLidar C1 from Slamtec](https://www.slamtec.com/en/c1).

Instead of forcing all navigation nodes to process raw standard ROS messages, this node splits the optimized data into two custom `msgs/Lidar` streams: one for general localization and a dedicated, lightweight stream for immediate obstacle detection.

---

## 2. Prerequisites

The C1 ROS node must be running in parallel. Either use the main launch file `robot_launch.py` or run the driver standalone:

```bash
ros2 run rplidar_ros rplidar_node \
  --ros-args \
  -p serial_port:=/dev/ttyUSB0 \
  -p serial_baudrate:=460800 \
  -p scan_mode:=DenseBoost \
  -p frame_id:=laser
```

---

## 3. ROS 2 Interface (Topics)

The node interacts with the ROS 2 ecosystem through the following topics:

| Type | Topic | Message Type | Description |
| :--- | :--- | :--- | :--- |
| **Subscription** | `/scan` | `sensor_msgs/msg/LaserScan` | Raw scan data published directly by the official Slamtec driver. |
| **Publication** | `/robot/lidar` | `msgs/msg/Lidar` | Contains all valid points (angles and distances) extracted from the raw scan. Used for mapping and localization. |
| **Publication** | `/robot/lidar_obstacles` | `msgs/msg/Lidar` | Contains strictly the points that are closer than the defined `obstacle_range`. Used by path-planning and collision avoidance. |

---

## 4. Raw Lidar Output & Processing Logic

### A. Understanding the Raw Output
The raw lidar output is a message of type `LaserScan`. The parameters we are interested in are `angle_min`, `angle_max`, and `angle_increment` for the angle, and `ranges` for the distances. 

The C1 lidar always does a full spin before sending a message, so you can expect `angle_min` and `angle_max` to always be equal to `-3.14` and `3.14` respectively. Therefore, all values in the list of distances (`ranges`) correspond to all the angles between `-3.14` and `3.14` with a step of `angle_increment` (which is about `0.08` rad). The distances in `ranges` are measured in meters, and all angle values are in radians.

### B. Data Filtering and Splitting
Upon receiving a `LaserScan` message via the `scan_callback`, the node iterates through the array of distances (`ranges`):
1. **Validity Check:** It verifies if the distance $r$ is a finite number using `math.isfinite(r)` to filter out hardware errors or infinite readings.
2. **Global Array:** Valid points are appended to the main arrays (`angles_all`, `dists_all`).
3. **Obstacle Array:** If a valid distance $r \le \text{obstacle\_range}$, the point is simultaneously appended to the dedicated obstacle arrays (`angles_obs`, `dists_obs`).

### C. Sensor-Optimized Quality of Service (QoS)
To handle high-frequency sensor data efficiently, the node overrides the default ROS 2 QoS profile for its subscription. It uses a custom `SENSOR_QOS` profile configured with `BEST_EFFORT` reliability (better to drop an old packet than delay a new one) and `KEEP_LAST` history with `depth=1`.

---

## 5. ROS Parameters

The following parameters can be configured at runtime (falling back to `robot_config.py` defaults if not specified):

| Parameter | Type | Default | Description |
|---|---|---|---|
| `min_distance` | `float` | `0.05 m` | Minimum valid measurement distance. |
| `max_distance` | `float` | `6.0 m` | Maximum valid measurement distance. |
| `obstacle_range` | `float` | `0.5 m` | Distance threshold for publishing to `/robot/lidar_obstacles`. |

---

## 6. Visualizer

You can easily visualize the Lidar output during development or debugging using the simulation tools:
```bash
ros2 run simulation lidar_visualizer
```

---

## 7. Required Dependencies

This node relies on the following modules and packages:
* `rclpy` (ROS 2 Python Client Library)
* `math` (Standard Python library for finite checks)
* `sensor_msgs.msg` (For standard `LaserScan` messages)
* `msgs.msg` (Custom package containing the `Lidar` message definition)
* `robot.robot_config` (Centralized configuration file)