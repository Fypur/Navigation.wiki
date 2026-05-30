## 1. General Description
The `Automatic` node acts as the autonomous brain of the robot. Its primary role is to navigate the robot from its current position to a designated target destination $(X, Y)$ while dynamically avoiding obstacles in real-time. 

It is designed for a 4-wheel **Mecanum drive** chassis and utilizes the **Dynamic Window Approach (DWA)** algorithm to compute the optimal safe velocities ($v_x, v_y, \omega_z$).

---

## 2. ROS 2 Interface (Topics)

The node interacts with the system through the following topics:

### Subscriptions
* **`/robot/enable_auto`** (`std_msgs/msg/Bool`): Toggles the autonomous mode on or off. When disabled, the node stops the robot and enters standby.
* **`/robot/automatic_goal`** (`geometry_msgs/msg/Point`): Receives the target $(X, Y)$ destination coordinates.
* **`/robot/pos`** (`geometry_msgs/msg/Pose2D`): Receives the robot's estimated absolute position ($x, y, \theta$), usually from the localization node.
* **`/robot/lidar_obstacles`** (`msgs/msg/Lidar`): Receives the filtered list of Lidar points classified as immediate obstacles.

### Publications
* **`/robot/command`** (`msgs/msg/RPMs`): Publishes the target speeds (in Revolutions Per Minute) for each of the four wheels.

---

## 3. Core Algorithms

### A. Dynamic Window Approach (DWA)
The node computes the optimal local trajectory using a custom DWA implementation. At every control loop iteration (`AUTO_LOOP_HZ`), the algorithm performs the following steps:

1. **Velocity Space Generation:** It generates a "Dynamic Window" of reachable velocities ($v_x, v_y, \omega_z$) based on the robot's current speed and its maximum acceleration capabilities (`DWA_MAX_ACC_V`, `DWA_MAX_ACC_W`).
2. **Trajectory Simulation:** For every velocity combination in the window, it simulates the robot's path for a short future duration (`DWA_SIM_TIME`).
3. **Collision Checking:** It evaluates the simulated trajectory against known obstacles. If a trajectory leads to a collision (closer than `DWA_ROBOT_RADIUS + DWA_OBSTACLE_MARGIN`), it is instantly discarded.
4. **Trajectory Scoring:** Safe trajectories are evaluated based on a cost function balancing four main objectives:
   * **Heading:** How well the trajectory aligns with the goal (`DWA_W_HEADING`).
   * **Clearance:** Distance to the nearest obstacle (`DWA_W_CLEARANCE`).
   * **Velocity:** Encourages faster movement to reach the goal quickly (`DWA_W_VELOCITY`).
   * **Goal Distance:** How close the end of the simulated trajectory gets to the target (`DWA_W_GOAL_DIST`).
5. **Execution:** The velocity combination with the highest total score is selected and sent to the kinematics engine.

### B. Obstacle Memory (Global Frame)
To prevent the robot from forgetting obstacles that temporarily leave the Lidar's field of view, the node features an obstacle memory system. 
* Lidar points are immediately transformed from the robot's local frame into the **global coordinate frame**. 
* This is a critical design choice: if obstacles were stored locally, rotating the robot would cause those points to artificially rotate with it, creating "ghost" obstacles.
* Points older than `OBSTACLE_MEMORY_SEC` are automatically purged from the memory to adapt to dynamic environments.

### C. Recovery State Machine
If the robot gets completely surrounded and the DWA algorithm cannot find any safe trajectory for `STUCK_COUNT_THRESH` consecutive ticks, a recovery state machine takes over:
1. **Backup Phase:** The robot reverses blindly for `RECOVERY_BACKUP_S` seconds.
2. **Rotate Phase:** The robot rotates in place for `RECOVERY_ROTATE_S` seconds to scan for a new clear path. The rotation direction alternates on each recovery attempt to maximize the chances of escaping a trap.
3. **Resume:** The DWA algorithm takes control again.

### D. Mecanum Inverse Kinematics
Once the optimal velocity vector ($v_x, v_y, \omega_z$) is determined by the DWA, it is transformed into individual wheel speeds using Mecanum inverse kinematics:

$$fl = v_x - v_y - \omega_z$$
$$fr = v_x + v_y + \omega_z$$
$$rr = v_x - v_y + \omega_z$$
$$rl = v_x + v_y - \omega_z$$

The values are then normalized to prevent motor saturation and mapped to actual RPM commands between `MIN_RPM` and `MAX_RPM`.

---

## 4. Key Configuration Parameters

The node behavior is heavily customizable via the `robot_config.py` file. Key parameters include:

| Category | Parameters |
| :--- | :--- |
| **DWA Weights** | `DWA_W_HEADING`, `DWA_W_CLEARANCE`, `DWA_W_VELOCITY`, `DWA_W_GOAL_DIST` |
| **Kinematic Limits** | `DWA_MAX_VX`, `DWA_MAX_VY`, `DWA_MAX_WZ`, `DWA_MAX_ACC_V`, `DWA_MAX_ACC_W` |
| **Safety Thresholds** | `DWA_ROBOT_RADIUS`, `DWA_OBSTACLE_MARGIN`, `DWA_LETHAL_DIST` |
| **Recovery** | `STUCK_COUNT_THRESH`, `RECOVERY_BACKUP_S`, `RECOVERY_ROTATE_S` |