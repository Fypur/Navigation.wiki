## 1. General Philosophy & Architecture

The Simulation Node is designed to act as a **digital twin** for the physical robot. Its core philosophy is to simulate **only the hardware-dependent elements**:
* **Physical Sensors**: Virtual Lidar (`/robot/lidar`) and virtual encoders (`/robot/encoders`).
* **Robot Physics**: Real-world movements, inertia, and collisions using a 2D physics engine (`pymunk`).
* **Ground Truth & Odometry**: Absolute positioning within the virtual world.

Crucially, the simulation is designed to interface seamlessly with the rest of the software stack. It replaces the physical hardware layer and the low-level motor controller, taking RPM commands directly and simulating the physical outcomes.

---

## 2. Architecture Diagram

```mermaid
graph TD
    subgraph REAL ROS 2 NODES
        A[console.py] -->|/robot/command| B(Simulation Node)
        E[automatic.py] -->|/robot/command| B
    end

    subgraph SIMULATION NODE
        B -->|Target RPMs| C[Pymunk Physics Engine]
        C -->|Calculates Actual Speeds| D[Virtual Sensors]
    end

    D -->|/robot/encoders| F[localization.py]
    D -->|/robot/lidar| F
    D -->|/robot/lidar_obstacles| E
    
    F -->|/robot/pos| E
    F -->|/robot/pos| G[Pygame Renderer]
    C -->|Ground Truth| G
```

---

## 3. ROS 2 Interface (Topics)

### Inputs (What the Simulation Receives)
* **`/robot/command`** (`msgs/msg/RPMs`): Target speeds for the four Mecanum wheels. The simulation applies an inertia model to smoothly ramp the current speeds toward these targets.
* **`/robot/pos`** (`geometry_msgs/msg/Pose2D`): The estimated position (usually from the localization node), used exclusively for visual comparison in the renderer (displayed as a blue circle).

### Outputs (What the Simulation Publishes)
* **`/robot/encoders`** (`msgs/msg/RPMs`): The *actual* measured RPMs of the wheels after the physics simulation step. If the robot hits a wall and stops moving, the virtual encoders will output 0 RPM, accurately reflecting the stall.
* **`/robot/lidar`** (`msgs/msg/Lidar`): A full 360° simulated raycast array (angles and distances) up to a maximum range of 6.0 meters.
* **`/robot/lidar_obstacles`** (`msgs/msg/Lidar`): A filtered subset of the Lidar scan, containing only points closer than the influence threshold (`2.0m`), heavily used by the autonomous navigation logic.

---

## 4. Physics Engine (`pymunk`) & Kinematics

The simulation relies on the `pymunk` 2D physics engine, operating entirely in **meters** for realistic physical behavior.

### The Physics Loop (`update_physics`)
1. **Inertia Simulation**: The virtual motors do not reach target speeds instantly. The code applies a proportional smoothing function to transition `current_rpms` towards `target_rpms`.
2. **Forward Kinematics**: It converts the RPMs of the four Mecanum wheels into intended global velocities ($v_x, v_y, \omega_z$) using standard holonomic equations. These velocities are fed to the Pymunk `robot_body`.
3. **Collision Step**: `self.space.step(dt)` applies these velocities to the physical body and resolves any collisions with the predefined static walls.
4. **Inverse Kinematics (Ground Truth Validation)**: After the physics step, the engine calculates the *actual* velocity the robot achieved (bridled by walls, friction, etc.). It then uses inverse kinematics to calculate what the encoders *should* read based on that actual movement, overwriting the `current_rpms`.

### Simulated Sensors (`publish_sensors`)
* **Lidar Raycasting**: A loop casts 360 rays (`self.space.segment_query_first`) from the robot's center outwards. It returns the exact distance to the first intersected collision shape (walls or obstacles) and populates the `Lidar` message.

---

## 5. Visualizer (`Pygame Renderer`)

The `Renderer` class provides a real-time visual debug interface running at `FPS` (30 Hz).
* **Coordinate Conversion**: Converts the physics engine's Cartesian coordinates (center = 0,0; Y goes up) into Pygame's pixel coordinates (top-left = 0,0; Y goes down) using the `PIXELS_PER_METER` ratio (100 px/m).
* **Display Elements**:
    * **Grey Lines**: Static physical walls and obstacles.
    * **White Square**: The robot's actual physical body (Ground Truth) with a red line indicating its heading.
    * **Blue Circle**: The robot's estimated position (from `/robot/pos`).
    * **Green Lines/Dots**: The simulated Lidar rays impacting obstacles.

---

## 6. Usage Scenarios

### Scenario A: Pure Simulation (Manual Driving)
Ideal for testing control logic without the physical robot.
```bash
# Terminal 1: Launch the virtual world
ros2 run simulation simulation

# Terminal 2: Launch the remote control
ros2 run robot console
# Use z/s/q/d/a/e to drive. The virtual robot will move, 
# and virtual sensors will publish realistic data.
```

### Scenario B: Autonomous Navigation Simulation
Test the DWA algorithm safely in a virtual environment.
```bash
# Terminal 1: Virtual world
ros2 run simulation simulation

# Terminal 2: Autonomous brain
ros2 run robot automatic

# Terminal 3: Console to trigger commands
ros2 run robot console
# Type: auto_enable on
# Type: auto_goal 2.0 2.0
# The virtual robot will navigate to the coordinates while avoiding virtual walls.
```

### Scenario C: Full Stack Testing (With Localization)
Test the entire sensor fusion stack virtually.
```bash
ros2 run simulation simulation
ros2 run robot localization
ros2 run robot console
# As you drive manually or autonomously, the simulation publishes raw encoders/lidar.
# Localization fuses them.
# The Pygame window will show both the Ground Truth (white square) 
# and the estimated position (blue circle) tracking each other, allowing you to visually monitor odometry drift.
```

---

## 7. Configuration & Tuning

Key parameters defined at the top of `simulation.py`:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `FREQ_PUB` | `0.1` (10 Hz) | The rate at which virtual sensors publish data (Lidar/Encoders). |
| `PIXELS_PER_METER`| `100.0` | Zoom level for the Pygame window. |
| `WHEEL_RADIUS` | `0.04` m | Physical wheel radius used for kinematics. |
| `LX`, `LY` | `0.15` m | Distance from robot center to wheel axles (used for rotational kinematics). |

### Modifying the Map
To change the test environment, edit the `create_map_in_meters()` function. Add new `pymunk.Segment` objects to define new walls or obstacles using standard Cartesian coordinates (in meters). Note that the origin (0,0) is at the center of the Pygame window.