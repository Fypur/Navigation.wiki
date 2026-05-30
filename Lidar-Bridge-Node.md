## 1. General Description
The `LidarNode` acts as a data bridge and pre-processing filter between the official Lidar hardware driver (e.g., `rplidar_ros`) and the custom software architecture of the robot. 

Instead of forcing all navigation nodes to process raw standard ROS messages, this node ingests standard `sensor_msgs/LaserScan` data, filters it, and splits it into two optimized custom `msgs/Lidar` streams: one for general localization and a dedicated, lightweight stream for immediate obstacle detection.

---

## 2. ROS 2 Interface (Topics)

The node interacts with the ROS 2 ecosystem through the following topics:

| Type | Topic | Message Type | Description |
| :--- | :--- | :--- | :--- |
| **Subscription** | `/scan` | `sensor_msgs/msg/LaserScan` | Raw scan data published directly by the official Lidar driver. |
| **Publication** | `/robot/lidar` | `msgs/msg/Lidar` | Contains all valid points (angles and distances) extracted from the raw scan. Used for mapping and localization. |
| **Publication** | `/robot/lidar_obstacles` | `msgs/msg/Lidar` | Contains strictly the points that are closer than the defined `obstacle_range`. Used by path-planning and collision avoidance algorithms. |

---

## 3. Internal Functionality

### A. Sensor-Optimized Quality of Service (QoS)
To handle high-frequency sensor data efficiently, the node overrides the default ROS 2 QoS profile for its subscription. It uses a custom `SENSOR_QOS` profile configured with:
* **Reliability:** `BEST_EFFORT` (It is better to drop an old packet than to delay a new one).
* **History:** `KEEP_LAST` with a `depth=1` (Only the absolute latest scan matters for real-time navigation).

### B. Data Filtering and Splitting
Upon receiving a `LaserScan` message via the `scan_callback`, the node iterates through the array of distances (`ranges`). 
1.  **Validity Check:** It first verifies if the distance $r$ is a finite number using `math.isfinite(r)` to filter out hardware errors or infinite readings.
2.  **Global Array:** Valid points are appended to the main arrays (`angles_all`, `dists_all`).
3.  **Obstacle Array:** If a valid distance $r \le \text{obstacle\_range}$, the point is simultaneously appended to the dedicated obstacle arrays (`angles_obs`, `dists_obs`).

### C. Continuous Publication
The node ensures that both the main `/robot/lidar` and the `/robot/lidar_obstacles` topics are published at every scan cycle. 
*Note: The obstacle topic is intentionally published even if the array is empty. This is a critical design choice allowing downstream path-planning nodes to know when the path is entirely clear of obstacles*.

---

## 4. Configuration Parameters

The node behavior can be tuned dynamically via ROS 2 parameters, which fall back to default constants defined in `robot.robot_config`.

| Parameter Name | Default Value (Fallback) | Description |
| :--- | :--- | :--- |
| `min_distance` | `LIDAR_MIN_DIST` or $0.05$ m | Minimum range threshold. Distances below this value are typically considered sensor noise or internal chassis reflections. |
| `max_distance` | `LIDAR_MAX_RANGE_M` or $6.0$ m | The operational maximum range of the Lidar for this specific application. |
| `obstacle_range` | `LIDAR_OBSTACLE_RANGE` or $2.0$ m | The crucial threshold for safety. Any point detected closer than this distance is classified as an obstacle and routed to the obstacle topic. |

---

## 5. Required Dependencies

This node relies on the following modules and packages:
* `rclpy` (ROS 2 Python Client Library)
* `math` (Standard Python library for finite checks)
* `sensor_msgs.msg` (For standard `LaserScan` messages)
* `msgs.msg` (Custom package containing the `Lidar` message definition)
* `robot.robot_config` (Centralized configuration file for default thresholds)