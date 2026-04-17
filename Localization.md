## Overview

The ```localization``` node acts as the "spatial brain" of the robot. Its primary role is to fuse data from the internal sensors (motors encoders) and external sensors (Lidar) to provide a real-time estimate of the robot's potsition ($x,y$) and orientation ($\theta$) within its environment.

## ROS2 Interface
### Subscription (Inputs)
| Topic | Type | Description|
| :--- | :--- | :--- |
|`/robot/encoders` | `msgs/msg/RPMs` | Rotational speed of the 4 wheels (FL, FR, RL, RR). |
| `/robto/lidar` | `msgs/msg/Lidar` | Scan data (angles and distances for environment matching. |

### Publication (Outputs)
| Topic | Type | Description |
| :--- | :--- | :--- |
| `/robot/pos` | `geometry_msgs/msg/Pose2D` | Estimated robot pose ($x, y, \theta$) in the world frame.|

---

### Mathematical Model

The node uses **Forward Kinematics** to convert Revolutions Per Minute (RPM) into linear and angular velocities.

**Longitudinal Velocity ($v_x$) Equation:**
$$v_x = \frac{R}{4} \times (w_{fl} + w_{fr} + w_{rl} + w_{rr})$$

> *Where **R** is the wheel radius and **w** is the angular velocity in rad/s.*

## Theory: Sensor Fusion and the ICP Algorithm

To achieve robust localization, this node combines two complementary sources of information. This is known as **Sensor Fusion**.

### 1. The Two Information Sources

| Sensor | Type | Advantages | Disadvantages |
| :--- | :--- | :--- | :--- |
| **Encoders (Odometry)** | Proprioceptive (Internal) | Very fast, high frequency (smooth). | Subject to **drift**. The error accumulates over time due to wheel slip and uneven terrain. |
| **Lidar (Laser)** | Exteroceptive (External) | Absolute precision, fixed reference based on the real environment. | Slower, computationally heavy. Can get lost if the robot turns too abruptly (scan distortion). |

### 2. The Fusion Logic
The goal of this node is to use the speed of odometry to compensate for the slowness of the Lidar, and the precision of the Lidar to correct the odometry drift:
1. **The Estimation (Prior):** The encoders calculate a rapid displacement: *"I estimate I moved forward by 5 cm."*
2. **The Correction (Posterior):** The Lidar uses this estimate as a starting point to align its scan points with the real-world walls and concludes: *"After verifying against the wall geometry, we actually moved forward by 4.8 cm."*

---

### 3. The ICP (Iterative Closest Point) Algorithm

The core of the Lidar correction is the **ICP** algorithm. Its goal is to perfectly align the point cloud of the current scan ($T$) onto the point cloud of the previous scan or map ($T-1$).

The `_run_icp` function executes the following loop:

1. **Association:** For each point in the current scan, the algorithm finds the geometrically closest point in the reference scan.
2. **Estimation (SVD):** It calculates the transformation matrix — translation $(\Delta x, \Delta y)$ and rotation $(\Delta \theta)$ — that minimizes the average distance (mean squared error) between all these point pairs.

### How to extract Rotation via SVD
While computing the translation ($\Delta x, \Delta y$) between two Lidar scans is relatively straightforward by comparing their centroids, determining the precise rotation angle ($\Delta \theta$) is mathematically complex. To solve this efficiently, our ICP algorithm utilizes **Singular Value Decomposition (SVD)**. Once the paired points from both scans are centered around the origin, we calculate their cross-covariance matrix. SVD is then applied to decompose this matrix, allowing us to isolate and extract the mathematically optimal rotation matrix ($R$). This linear algebra technique guarantees the most accurate angular alignment possible, minimizing the mean squared error even when the Lidar data contains noise or slight distortions.