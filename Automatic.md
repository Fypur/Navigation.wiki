# Automatic Node (Autonomous Navigation)

## Overview
The `automatic` node is the core intelligence of the robot's autonomous navigation. It uses the **Artificial Potential Field (APF)** algorithm to calculate real-time trajectories. By subscribing to the robot's current position and the Lidar's obstacle data, it computes physical "forces" to guide the robot toward a target destination while actively pushing it away from detected collisions.

This node is built on top of `SteadyNode` to ensure timer stability within WSL2 environments.

## ROS 2 Topics

### Subscribed Topics
* **`/robot/lidar_obstacles`** (`msgs/msg/Lidar`)
  Receives arrays of `angles` and `distances` for obstacles strictly within the danger zone. Used to calculate the repulsive force.
* **`/robot/pos`** (`geometry_msgs/msg/Pose2D`)
  Receives the current position (`x`, `y`) and orientation (`theta`) of the robot. *(Note: This topic currently requires an odometry node to be fully operational).*

### Published Topics
* **`/robot/command`** (`msgs/msg/Command`)
  Publishes the calculated speed commands for the 4 wheels. The message uses the `action='speed'` identifier, mapping `arg1` to `arg4` to the respective wheel PWM values.

## Algorithm Details: APF & Kinematics

### 1. Artificial Potential Field (APF)
The algorithm runs at a fixed frequency (`PUBLISH_HZ = 10.0`). At each iteration, it computes a resultant force vector ($F_{total}$):
* **Attractive Force:** Pulls the robot toward `(GOAL_X, GOAL_Y)`. Scaled by the `K_ATT` gain.
* **Repulsive Force:** Pushes the robot away from obstacles. Scaled by `K_REP`. It is inversely proportional to the distance of the obstacle and is only active within the `D0` radius.

### 2. Kinematic Conversion
The resulting forces ($F_x$, $F_y$) are projected into the robot's local frame to determine the required linear velocities ($V_x$, $V_y$) and angular velocity ($\omega$) to align the heading.
These velocities are then passed through a 4-wheel kinematic model to calculate individual wheel speeds (Front-Left, Front-Right, Back-Right, Back-Left), which are normalized and scaled to the `MAX_SPEED` PWM value (0-200).

## Configuration Parameters
Currently, the node uses hardcoded variables for configuration. *(Roadmap: These will be migrated to dynamic ROS parameters in the future).*

| Variable | Current Value | Description |
| :--- | :--- | :--- |
| `GOAL_X`, `GOAL_Y` | `1.0`, `0.0` | Target destination coordinates (in meters) relative to the starting frame. |
| `K_ATT` | `1.5` | Attractive force gain. |
| `K_REP` | `0.8` | Repulsive force gain. |
| `D0` | `0.5 m` | Influence radius of obstacles (must match Lidar's `obstacle_range`). |
| `MIN_DIST` | `0.05 m` | Minimum distance threshold to prevent division by zero in APF math. |
| `MAX_SPEED` | `200` | Maximum PWM value sent to the control node. |