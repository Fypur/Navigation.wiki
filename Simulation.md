# Architecture Optimisée - Simulation + Control Réel

Philosophie

La simulation simule **uniquement** ce qui dépend du matériel:
- **Capteurs physiques** : lidar, encoders
- **Physique du robot** : mouvements, collisions
- **Positionnement** : odometry

La simulation **utilise** le code réel:
- **Nœud control.py réel** : contrôle des moteurs
- **Nœud console/automatic réels** : génération commandes
- **Nœud localization réel** : (optionnel) fusion capteurs

---

## Architecture Complète

```
┌─────────────────────────────────────────────────────────────┐
│                    NŒUDS RÉELS (ROS 2)                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  console.py                control.py                       │
│      ↓                           ↓                          │
│  /robot/command           /robot/wheels (PWM)               │
│      ├────────────────────────────┤                         │
│                                   ↓                         │
│                    ┌──────────────────────┐                 │
│                    │                      │                 │
│                    │   SIMULATION NODE    │  ← Cette partie │
│                    │ (Physique + Capteurs)|                 │
│                    │                      │                 │
│                    └──────────────────────┘                 │
│                    ↓    ↓    ↓    ↓                         │
│            /robot/    /robot/  /robot/  /robot/             │
│            encoders  lidar     pos      health              │
│               ↓        ↓        ↓                           │
│            (vérifie) (vérifie)(utilise)                     │
│                                                             │
│  localization.py (optionnel)   automatic.py (optionnel)     │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## Topics

### Input (Simulation Reçoit)
```
/robot/wheels (WheelSpeeds)
├─ front_left_wheel_speed    (PWM: -255 à +255)
├─ front_right_wheel_speed   (PWM: -255 à +255)
├─ back_right_wheel_speed    (PWM: -255 à +255)
└─ back_left_wheel_speed     (PWM: -255 à +255)

Source: control.py (nœud réel, utilise PID pour convertir RPM → PWM)
```

### Output (Simulation Publie)
```
/robot/encoders (RPMs)
├─ front_left_rpm    : Calculé via cinématique réelle
├─ front_right_rpm   : Basé sur vitesse physique
├─ back_right_rpm    : Simulation Pymunk
└─ back_left_rpm

/robot/lidar (Lidar)
├─ angles[]   : 360 rayons (1° chacun)
└─ distances[]  : Distance obstacles (m)

/robot/lidar_obstacles (Lidar)
├─ angles[]   : Obstacles filtrés (D < 0.5m)
└─ distances[]  : Uniquement les obstacles proches

/robot/pos (Pose2D)
├─ x     : Position estimée (m)
├─ y     : Position estimée (m)
└─ theta : Orientation (rad)

/robot/health (Health)
├─ state  : "OK"
└─ name   : "driver"
```

---

Cycle de Contrôle (10 Hz)

```
┌─────────────────────────────────────────────┐
│  1. Console/Automatic génère commandes      │
│     (RPM cibles)                            │
│     /robot/command (RPMs)                   │
└─────────────────────┬───────────────────────┘
                      ↓
┌─────────────────────────────────────────────┐
│  2. Control.py (nœud réel)                  │
│     - Reçoit /robot/command (RPM)           │
│     - Calcule PID pour chaque roue          │
│     - Publie /robot/wheels (PWM)            │
└─────────────────────┬───────────────────────┘
                      ↓
┌─────────────────────────────────────────────┐
│  3. Simulation reçoit PWM                   │
│     - Convertit PWM → vitesses (pixels/s)   │
│     - Applique au robot Pymunk              │
│     - Simule physique                       │
└─────────────────────┬───────────────────────┘
                      ↓
┌─────────────────────────────────────────────┐
│  4. Simulation publie capteurs              │
│     - Encoders (vitesse réelle → RPM)       │
│     - Lidar (raycasting 360°)               │
│     - Position (odometry)                   │
│     - Health (heartbeat)                    │
└─────────────────────┬───────────────────────┘
                      ↓
            ┌─────────┴─────────┐
            ↓                   ↓
    Localization (optionnel)  Automatic (optionnel)
      Fuse capteurs             Navigation autonome
```

---

## Scénarios d'Utilisation

Scénario A: Test Manuel Simple
```bash
# Terminal 1 - Simulation seule
ros2 run simulation simulation

# Terminal 2 - Control + Console
ros2 run robot control
ros2 run robot console

# En console: z/s/q/d/a/e
#  Control reçoit RPM et publie PWM
#  Simulation reçoit PWM et simule physique
#  Encoders, lidar, pos sont publiés
```

Scénario B: Navigation Autonome Simulée
```bash
# Terminal 1
ros2 run simulation simulation

# Terminal 2-3
ros2 run robot control
ros2 run robot automatic

# Terminal 4
ros2 run robot console
# Commandes: auto_enable on, auto_goal 3.0 3.0

#  Automatic génère commands
#  Control convertit → PWM
#  Simulation reçoit PWM
#  Robot navigue autonomement
```

Scénario C: Avec Localization Réelle
```bash
# Terminal 1
ros2 run simulation simulation

# Terminal 2-3
ros2 run robot control
ros2 run robot localization

# Terminal 4
ros2 run robot console
# Actions: mouvement

#  Simulation publie /robot/encoders
#  Localization fuse encoders + lidar
#  /robot/pos utilisé par automatic
```
---

## Configuration

```python
# src/simulation/simulation/simulation.py

# Physique du robot - ADAPTER AU ROBOT
WHEEL_RADIUS = 0.04      # Rayon des roues (4cm)
LX = 0.15                # Distance avant-arrière (m)
LY = 0.15                # Distance gauche-droite (m)

# Conversion PWM → Vitesse
# Supposée: PWM 255 = 160 RPM
# À ADAPTER selon votre moteur réel !
# Si vrai moteur = 200 RPM max : modifier la constante

# Lidar
max_range_px = 300.0     # Portée (300px = 3m)
D0_INFLUENCE = 0.5       # Rayon obstacles (0.5m)

# Simulation
FPS = 10                 # Framerate physique
PIXELS_PER_METER = 100   # Échelle
```

---

## Chaîne de Vérité

Vrai Robot
```
PWM → Moteurs → Robot se déplace → Encoders mesurent position
      (Physics Réelle)
```

Simulation
```
PWM → Pymunk Physics → Robot se déplace en simulation → Encoders calculés
      (Identique) ← même conversion que moteurs réels
```

Vérification
```
Si (control.py conversion PWM→RPM) == (simulation conversion PWM→encoders)
    Alors simulation = vraie robot en test virtuel 
Sinon
    Mismatch: vérifier constantes conversion 
```

## Validation

Test 1: PWM Reçus Correctement
```bash
# Terminal 1
ros2 run simulation simulation

# Terminal 2
ros2 run robot control

# Terminal 3
ros2 topic echo /robot/wheels
# Vous devriez voir PWM qui change
```

Test 2: Encoders Calculés Correctement
```bash
# Avancer 10 secondes avec console
ros2 run robot console
# Appuyer z

# Monitor
ros2 topic echo /robot/encoders
#  RPM doivent être > 0
#  Doivent correspondre à la vitesse affichée pygame
```

Test 3: Navigation Autonome
```bash
ros2 run simulation simulation
ros2 run robot control
ros2 run robot automatic
ros2 run robot console

# En console: auto_enable on, auto_goal 2.0 2.0
#  Robot doit naviguer vers (2.0, 2.0)
```

---

##  Détails Techniques

### Conversion PWM → Vitesse

```
PWM 255 (max)
    ↓
160 RPM (moteur max, à vérifier)
    ↓
160 × 2π × 0.04 / 60 ≈ 0.67 m/s
    ↓
0.67 × 100 ≈ 67 pixels/s
```

Adapter la constante !

---
##  Comprendre le Flux

### De Console à Simulation (Manuel)
```
console.py (user input: z)
    ↓
    RPM command  (e.g., 100 RPM all wheels)
    ↓ /robot/command
control.py (PID tuning)
    ↓
    PWM output  (e.g., 180 PWM all wheels)
    ↓ /robot/wheels
simulation.py (physics)
    ↓
    Convert PWM → velocity (67 pixels/s)
    ↓
    Apply to Pymunk wheels
    ↓
    Compute real encoders (≈100 RPM)
    ↓
    Publish /robot/encoders
    ↓ (Pygame visualizes)
```

### De Automatic à Simulation (Autonome)
```
automatic.py (APF algorithm)
    ↓
    RPM command  (obstacle avoidance)
    ↓ /robot/command
control.py (PID)
    ↓
    PWM output
    ↓ /robot/wheels
simulation.py
    ↓ (same as above)
    ↓
    /robot/encoders, /robot/lidar, /robot/pos
    ↓
localization.py (fuses encoders + lidar)
    ↓
    Better /robot/pos estimate
    ↓
automatic.py (uses for next iteration)
```
---

**Commencer:** `ros2 run simulation simulation`

**Puis:** `ros2 run robot control && ros2 run robot console`

# Simulation - Cheatsheet
##  Démarrage rapide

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

Input (Simulation reçoit)
```
/robot/wheels
  ← front_left_wheel_speed (PWM: -255 à +255)
  ← front_right_wheel_speed
  ← back_right_wheel_speed
  ← back_left_wheel_speed

Source: nœud control.py (réel)
```

Output (Simulation publie)
```
/robot/encoders      → RPM réels (calculés cinématiquement)
/robot/lidar         → Scan 360°
/robot/lidar_obstacles → Obstacles filtrés (D < 0.5m)
/robot/pos           → Position estimée (odometry)
/robot/health        → Heartbeat
```

---

##  Scénarios

Scénario A: Test Manuel Complet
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

Scénario B: Navigation Autonome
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

Scénario C: Avec Localization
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

Test 1: Ça démarre?
```bash
ros2 run simulation simulation
#  Fenêtre pygame
#  Robot au centre
```

Test 2: Control connect?
```bash
# Terminal 2
ros2 run robot control
ros2 run robot console

# Terminal 3
ros2 topic echo /robot/wheels
# Taper z en console
#  PWM doivent changer
```

Test 3: Simulation reçoit?
```bash
# Monitor encoders
ros2 topic echo /robot/encoders
# Taper z en console
#  RPM doivent être > 0
#  Doivent croître/décroire avec z/s
```

Test 4: Auto-navigation?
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

