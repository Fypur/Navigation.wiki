# Pense-Bête - Simulation Optimisée

##  Démarrage en 30 secondes

```bash
# Terminal 1 - Simulation
ros2 run simulation simulation

# Terminal 2 - Control (nœud réel)
ros2 run robot control

# Terminal 3 - Console
ros2 run robot console
```

**Puis taper:** `z` (forward), `s` (back), `q/d` (turn), `a/e` (strafe)

---

##  Approche
```
Simulation RÉUTILISE control.py réel 
  ↓
Simulation reçoit /robot/wheels (PWM)
  ↓
Une seule source de vérité
```

---

##  Topics Clés

### Input (Simulation reçoit)
```
/robot/wheels
  ← front_left_wheel_speed (PWM: -255 à +255)
  ← front_right_wheel_speed
  ← back_right_wheel_speed
  ← back_left_wheel_speed

Source: nœud control.py (réel)
```

### Output (Simulation publie)
```
/robot/encoders      → RPM réels (calculés cinématiquement)
/robot/lidar         → Scan 360°
/robot/lidar_obstacles → Obstacles filtrés (D < 0.5m)
/robot/pos           → Position estimée (odometry)
/robot/health        → Heartbeat
```

---

##  Scénarios

### Scénario A: Test Manuel Complet
```bash
# Terminal 1
ros2 run simulation simulation

# Terminal 2
ros2 run robot control

# Terminal 3
ros2 run robot console

# Taper: z/s/q/d
Console → RPM command
Control (PID réel) → PWM
Simulation reçoit PWM
Simulation simule physique + capteurs
Encoders publiés (réalistes)
Lidar publié (360°)
```

### Scénario B: Navigation Autonome
```bash
# Terminal 1
ros2 run simulation simulation

# Terminal 2
ros2 run robot control

# Terminal 3
ros2 run robot automatic

# Terminal 4
ros2 run robot console
# Commandes: auto_enable on, auto_goal 2.0 2.0
```

### Scénario C: Avec Localization
```bash
# Terminal 1
ros2 run simulation simulation

# Terminal 2-3
ros2 run robot control
ros2 run robot localization

# Terminal 4
ros2 run robot console

```

---

##  Flux Complet

```
Console
   ↓ (RPM commands)
Control (PID réel)
   ↓ (PWM output)
Simulation
   ├→ Convert PWM to velocity
   ├→ Apply to Pymunk physics
   ├→ Publish /robot/encoders (RPM réels)
   ├→ Publish /robot/lidar (360°)
   ├→ Publish /robot/pos (odometry)
   └→ Pygame visualization
```
---

## Tests Rapides

### Test 1: Ça démarre?
```bash
ros2 run simulation simulation
#  Fenêtre pygame
#  Robot au centre
```

### Test 2: Control connect?
```bash
# Terminal 2
ros2 run robot control
ros2 run robot console

# Terminal 3
ros2 topic echo /robot/wheels
# Taper z en console
#  PWM doivent changer
```

### Test 3: Simulation reçoit?
```bash
# Monitor encoders
ros2 topic echo /robot/encoders
# Taper z en console
#  RPM doivent être > 0
#  Doivent croître/décroire avec z/s
```

### Test 4: Auto-navigation?
```bash
ros2 run simulation simulation
ros2 run robot control
ros2 run robot automatic
ros2 run robot console

# En console:
auto_enable on
auto_goal 2.0 2.0

#  Robot se déplace vers (2.0, 2.0)
```

---

## Build & Run

```bash
# Build (une fois)
colcon build --packages-select simulation

# Source
source install/setup.bash

# Run
ros2 run simulation simulation
```

