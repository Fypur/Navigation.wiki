## 1. General Philosophy & Architecture

The Simulation Node is designed to act as a **digital twin** for the physical robot. Its core philosophy is to simulate **only the hardware-dependent elements**:
* **Physical Sensors**: Virtual Lidar (`/robot/lidar`) and virtual encoders (`/robot/encoders`).
* **Robot Physics**: Real-world movements, inertia, and collisions using a 2D physics engine (`pymunk`).
* **Ground Truth & Odometry**: Absolute positioning within the virtual world.

Crucially, the simulation **reuses the exact same software stack** as the real robot. It simply replaces the physical hardware layer:
* **`control.py`**: Runs unchanged to convert RPM commands into motor outputs.
* **`console.py` / `automatic.py`**: Run unchanged to generate movement commands.
* **`localization.py`**: Runs unchanged to fuse virtual sensor data.

---

## 2. Architecture Diagram

```mermaid
graph TD
    subgraph REAL ROS 2 NODES
        A[console.py] -->|/robot/command| B(control.py)
        E[automatic.py] -->|/robot/command| B
    end

    subgraph SIMULATION NODE
        B -->|/robot/wheels PWM| C[Pymunk Physics Engine]
        C -->|Calculates Real Speeds| D[Virtual Sensors]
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
* **`/robot/command`** (`msgs/msg/RPMs`): Target speeds for the four Mecanum wheels. *(Note: The current architecture directly receives RPM commands, bypassing the real `control.py` PWM conversion for simpler standalone simulation).*
* **`/robot/pos`** (`geometry_msgs/msg/Pose2D`): The estimated position (usually from the localization node) used solely for visual comparison in the renderer.

### Outputs (What the Simulation Publishes)
* **`/robot/encoders`** (`msgs/msg/RPMs`): The *actual* measured RPMs of the wheels after physics simulation (e.g., if the robot hits a wall, the wheels stop, and RPM drops to 0).
* **`/robot/lidar`** (`msgs/msg/Lidar`): A full 360° simulated raycast array (angles and distances).
* **`/robot/lidar_obstacles`** (`msgs/msg/Lidar`): A filtered subset of the Lidar scan, containing only points closer than `D0_INFLUENCE` (default 2.0m).

---

## 4. Physics Engine (`pymunk`) & Kinematics

The simulation relies on the `pymunk` 2D physics engine, operating entirely in **meters** for realistic behavior.

### The Physics Loop (`update_physics`)
1. **Inertia Simulation**: Target RPMs smoothly ramp up/down to simulate motor inertia.
2. **Forward Kinematics**: Converts the current RPMs of the four wheels into intended global velocities ($v_x, v_y, \omega_z$) using Mecanum drive equations.
3. **Collision Step**: `self.space.step(dt)` applies these velocities to the physical body and resolves any collisions with the predefined static walls.
4. **Inverse Kinematics (Ground Truth Validation)**: After the physics step, the engine calculates the *actual* distance the robot moved (bridled by walls or friction). It then uses inverse kinematics to calculate what the encoders *should* read based on that actual movement.

### Simulated Sensors (`publish_sensors`)
* **Lidar Raycasting**: A loop casts 360 rays (`self.space.segment_query_first`) from the robot's center outwards up to `max_range_m` (6.0m). It returns the exact distance to the first intersected polygon.

---

## 5. Visualizer (`Pygame Renderer`)

The `Renderer` class provides a real-time visual debug interface running at `FPS` (30 Hz).
* **Coordinate Conversion**: Converts the physics engine's Cartesian coordinates (center = 0,0; Y goes up) into Pygame's pixel coordinates (top-left = 0,0; Y goes down) using `PIXELS_PER_METER` (100 px/m).
* **Display Elements**:
    * **Grey Lines**: Static physical walls and obstacles.
    * **White Square**: The robot's actual physical body (Ground Truth).
    * **Blue Circle**: The robot's estimated position (from `/robot/pos`).
    * **Green Lines/Dots**: The simulated Lidar rays impacting obstacles.

---

## 6. Usage & Scenarios

### Scenario A: Pure Simulation (Manual Driving)
Ideal for testing control logic without the physical robot.
```bash
# Terminal 1: Launch the virtual world
ros2 run simulation simulation

# Terminal 2: Launch the remote control
ros2 run robot console
# Use z/s/q/d/a/e to drive. The virtual robot will move, 
# and virtual sensors will publish data.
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
# As you drive, the simulation publishes raw encoders/lidar.
# Localization fuses them.
# The Pygame window will show both the Ground Truth (white square) 
# and the estimated position (blue circle) tracking each other.
```

---

## 7. Configuration & Tuning

Key parameters defined at the top of `simulation.py`:

| Parameter | Default | Description |
| :--- | :--- | :--- |
| `FREQ_PUB` | `0.1` (10 Hz) | The rate at which virtual sensors publish data. |
| `PIXELS_PER_METER`| `100.0` | Zoom level for the Pygame window. |
| `WHEEL_RADIUS` | `0.04` m | Physical wheel radius used for kinematics. |
| `LX`, `LY` | `0.15` m | Distance from robot center to wheel axles. |

### Modifying the Map
To change the test environment, edit the `create_map_in_meters()` function. Add new `pymunk.Segment` objects to define new walls or obstacles using standard Cartesian coordinates (in meters).