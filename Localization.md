## Overview

The ```localization``` node acts as the "spatial brain" of the robot. Its primary role is to fuse data from the internal sensors (motors encoders) and external sensors (Lidar) to provide a real-time estimate of the robot's potsition ($x,y$) and orientation ```($ \theta $)``` within its environment.

## ROS2 Interface
### Subscription (Inputs)
| Topic | Type | Description|
| :--- | :--- | :--- |
|`/robot/encoders` | `msgs/msg/RPMs` | Rotational speed of the 4 wheels (FL, FR, RL, RR). |
| `/robto/lidar` | `msgs/msg/Lidar` | Scan data (angles and distances for environment matching. |

### ublication (Outputs)
| Topic | Type | Description |
| :--- | :--- | :--- |
| `/robot/pos` | `geometry_msgs/msg/Pose2D` | Estimated robot pose ($x, y, \theta$) in the world frame.|

---

### Mathematical Model

The node uses **Forward Kinematics** to convert Revolutions Per Minute (RPM) into linear and angular velocities.

**Longitudinal Velocity ($v_x$) Equation:**
$$v_x = \frac{R}{4} \times (w_{fl} + w_{fr} + w_{rl} + w_{rr})$$

> *Where **R** is the wheel radius and **w** is the angular velocity in rad/s.*