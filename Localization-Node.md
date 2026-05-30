The `LocalizationNode` is a core component of the robot's software architecture developed under **ROS 2**. Its primary role is to estimate the robot's absolute pose in its global environment in real-time, represented by the coordinates $X$, $Y$, and the orientation $\theta$ (Theta).

To ensure an estimation that is smooth, responsive, and robust against long-term drift, this node performs **data fusion** combining kinematic odometry (high frequency, prone to slipping) and Lidar scan matching using the **ICP (Iterative Closest Point)** algorithm via the **Open3D** library (low frequency, corrective).

---

## 1. ROS 2 Interface

The node interacts with the rest of the robot's ecosystem through the following topics:

### Subscriptions
* **`/robot/encoders`** (`msgs/msg/RPMs`):
  Receives the rotational speeds in revolutions per minute (RPM) of the robot's four wheels. This topic feeds the kinematic model to calculate odometry.
* **`/robot/lidar`** (`msgs/msg/Lidar`):
  Receives the raw Lidar scans (arrays of angles and distances). This data is used for spatial realignment against the reference map.

### Publications
* **`/robot/pos`** (`geometry_msgs/msg/Pose2D`):
  Publishes the fused and corrected pose of the robot ($x$, $y$, $\theta$) at high frequency. This position is utilized by the navigation and path-planning nodes.

---

## 2. Architecture and State Variables

The node continuously maintains two distinct representations of the robot's position:

1. **The Fused Position (`self.x`, `self.y`, `self.theta`)**: This is the official estimation of the robot's pose. It is incremented by the odometry and continuously adjusted/corrected by the feedback from the ICP algorithm.
2. **The Raw Odometry Position (`self.odom_x`, `self.odom_y`, `self.odom_theta`)**: This position is the result of the pure, continuous integration of the encoders, without any external correction. It serves as a debugging reference to measure and monitor the system's accumulated drift.

---

## 3. Mathematical Kinematic Model

Upon receiving an encoder message, the RPMs are converted into angular velocities $\omega$ (in rad/s). If the movement exceeds the static noise threshold `ENCODER_NOISE_THRESHOLD`, the node applies the kinematic model of a **Mecanum wheel** chassis (4 independent drive wheels) to deduce the linear velocities ($v_x, v_y$) and angular velocity ($\omega_z$) in the robot's local frame.

### Forward Kinematics Equations

$$v_x = \frac{R}{4} (\omega_{fl} + \omega_{fr} + \omega_{rl} + \omega_{rr})$$

$$v_y = \frac{R}{4} (-\omega_{fl} + \omega_{fr} + \omega_{rl} - \omega_{rr})$$

$$\omega_z = \frac{R}{4(L_x + L_y)} (-\omega_{fl} + \omega_{fr} - \omega_{rl} + \omega_{rr})$$

* $R$: Wheel radius (`WHEEL_RADIUS`).
* $L_x$: Longitudinal half-distance between axles (`LX`).
* $L_y$: Transversal half-distance between wheels (`LY`).
* $\omega_{fl}, \omega_{fr}, \omega_{rl}, \omega_{rr}$: Angular velocities of the wheels (Front-Left, Front-Right, Rear-Left, Rear-Right).

**Design Note:** It is important to note that these kinematic equations essentially compute a simple average of the wheel velocities. This simplified model was deliberately chosen because the performance gain observed during testing with a more precise and complex theoretical model was not significant enough to justify the added computational overhead.

### Time Integration
The time step $dt$ is calculated dynamically and bounded to prevent temporal anomalies ($10^{-4} \le dt \le 1.0$ s). The relative displacement in the robot's frame is projected into the global frame using the current orientation:

$$\Delta x_{global} = (v_x \cos\theta - v_y \sin\theta) \cdot dt$$

$$\Delta y_{global} = (v_x \sin\theta + v_y \cos\theta) \cdot dt$$

$$\Delta\theta_{global} = \omega_z \cdot dt$$

This displacement is applied simultaneously to both the fused pose and the raw odometry pose. The global orientation is normalized at each iteration within the $[-\pi, \pi]$ interval using the `angle_wrap` function.

---

## 4. Lidar Scan Matching (ICP Algorithm)

As soon as a Lidar scan is available, the node attempts to correct the fused pose by aligning the scan points with a reference point cloud (`ref_pcd`).

### Step 1: Projection into Global Coordinates
The Lidar's polar measurements (angle $a$, distance $d$) are converted into local Cartesian coordinates, then projected into the global frame using the current fused pose:

$$x_{pt} = \text{self.x} + d \cdot \cos(a) \cdot \cos(\theta) - d \cdot \sin(a) \cdot \sin(\theta)$$

$$y_{pt} = \text{self.y} + d \cdot \cos(a) \cdot \sin(\theta) + d \cdot \sin(a) \cdot \cos(\theta)$$

Only valid points falling within the confidence range (`LIDAR_MIN_DIST` < $d$ < `LIDAR_MAX_RANGE_M - 0.05`) are kept. If the resulting cloud contains fewer than `ICP_MIN_POINTS`, the scan is ignored.

### Step 2: Point-to-Point Alignment
The ICP is initialized with an identity matrix (since the odometry has already pre-aligned the current scan onto the global frame). The estimation method used is Open3D's **Point-to-Point** (`TransformationEstimationPointToPoint`).
Convergence criteria are strictly configured (maximum 50 iterations, relative tolerance of $10^{-6}$ for both fitness and RMSE).

### Step 3: Safety Filters and Jump Rejection
To prevent a bad Lidar match (caused by a dynamic obstacle or a highly symmetrical environment) from corrupting the localization, two layers of validation are applied to the resulting transformation matrix $T$:

1. **Performance Indicators (Convergence Quality):**
   * The **Fitness** (proportion of correctly matched points) must be greater than `ICP_FITNESS_THRESHOLD`.
   * The **Inlier RMSE** (Root Mean Square Error of the matched points) must be lower than `ICP_INLIER_RMSE_THRESHOLD`.
2. **Geometric Discontinuity Filter (Violent Jumps):**
   * The calculated jump distance (translation requested by the ICP) must be lower than `ICP_MAX_JUMP_DIST`.
   * The jump angle (rotation requested by the ICP) must be lower than `ICP_MAX_JUMP_ANGLE`.

If any of these conditions fail, the ICP correction is rejected, a warning (`WARN`) is logged, and the node retains the pose estimated by the odometry for this iteration.

---

## 5. Dynamic Mapping (Reference Update)

To allow the robot to navigate beyond the area covered by its initial reference scan, the local map is built and enriched incrementally.

### Triggering an Update
The node evaluates the linear and angular distance traveled since the last map update. A new global scan is merged into the reference if and only if:
1. The linear displacement exceeds `LOC_DIST_THRESHOLD` **OR** the angular displacement exceeds `LOC_ANGLE_THRESHOLD`.
2. The alignment quality of the current scan is excellent ($\text{Fitness} > \text{ICP\_MAP\_UPDATE\_FITNESS}$).

### Voxel Grid Downsampling Optimization
Simply accumulating scans would cause an exponential growth in the number of points, saturating memory and making the ICP too slow for real-time processing. 
To counter this, the merged point cloud is systematically downsampled using a voxel grid (`voxel_down_sample`) of size `ICP_VOXEL_SIZE`. This operation keeps only a single average point per 3D cube, ensuring a constant point density and stable algorithmic performance.

---

## 6. Parameter Tuning Guide

All behavioral constants are imported from `robot.robot_config`. Here are the main levers for adjusting the node's robustness:

| Parameter | Description | Tuning Effect |
| :--- | :--- | :--- |
| `ENCODER_NOISE_THRESHOLD` | Threshold to filter static encoder noise. | Prevents stationary drift if the motors oscillate slightly when stopped. |
| `ICP_MAX_CORRESPOND_DIST` | Maximum search distance to pair two points during ICP. | Too high risks false alignments; too low prevents matching if the drift is large. |
| `ICP_FITNESS_THRESHOLD` | Minimum accepted matching score ($0.0$ to $1.0$). | Higher values make the system stricter about geometric similarity. |
| `ICP_MAX_JUMP_DIST` / `_ANGLE` | Maximum allowed translation/rotation for a single correction. | Prevents erratic "teleportation" jumps of the robot in case of bad convergence. |
| `LOC_DIST_THRESHOLD` / `_ANGLE` | Travel distance/angle required to add a scan to the map. | Determines the map enrichment frequency. Too high a frequency increases computational load. |
| `ICP_VOXEL_SIZE` | Size of the cubes for spatial downsampling of the map. | Larger values make the map lighter but less precise. Ideally set between 0.02 and 0.05 (2 to 5 cm). |