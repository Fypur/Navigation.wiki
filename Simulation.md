# Architecture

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

# Simulation - Usage
# Guide d'Utilisation du Jumeau Numérique

## Démarrage Rapide

Build du projet
```bash
cd ~/Navigation/robot_ws
colcon build --packages-select msgs simulation robot
source install/setup.bash
```

Lancer la simulation seule
```bash
# Terminal 1 - Simulation (jumeau numérique)
ros2 run simulation simulation
```

Affichage Pygame :
- Le robot (carré blanc)
- Les murs (gris)
- Les obstacles (gris)
- Les rayons du lidar (vert)
- La position et les RPM actuels

Contrôler le robot (dans un autre terminal)
```bash
# Terminal 2 - Console interactive
ros2 run robot console
```

Puis utiliser les commandes :
```
z/s - avancer/reculer
q/d - tourner
a/e - strafer
```

## Scénarios d'Utilisation

Pure Simulation (Recommandé pour développement)

```bash
# Terminal 1
ros2 run simulation simulation

# Terminal 2
ros2 run robot console
```

**Avantages** :
- Pas de dépendance au vrai robot
- Simulation complète et déterministe
- Parfait pour développer et tester

Navigation Autonome Simulée

```bash
# Terminal 1
ros2 run simulation simulation

# Terminal 2
ros2 run robot console  # (optionnel, pour changer la cible)

# Terminal 3
ros2 run robot automatic
```

Puis depuis la console :
```
auto_enable on      # Activer le mode automatique
auto_goal 3.0 3.0  # Fixer une cible à (3m, 3m)
```

Le robot se déplacera autonomement en évitant les obstacles !

Scénario C: Simulation + Nodes Réels (Hybride)

```bash
# Terminal 1 - Simulation
ros2 run simulation simulation

# Terminal 2 - Control réel
ros2 run robot control

# Terminal 3 - Encoders réels
ros2 run robot encoders

# Terminal 4 - Lidar réel
ros2 run robot lidar

# Terminal 5 - Localization
ros2 run robot localization

# Terminal 6 - Console
ros2 run robot console
```
## Topics Clés

Voir l'état en temps réel

```bash
# Position estimée
ros2 topic echo /robot/pos

# RPMs mesurés
ros2 topic echo /robot/encoders

# Obstacles détectés
ros2 topic echo /robot/lidar_obstacles

# Scan lidar complet
ros2 topic echo /robot/lidar

# Commandes envoyées au robot
ros2 topic echo /robot/command
```

Voir la fréquence des topics

```bash
ros2 topic hz /robot/encoders
ros2 topic hz /robot/lidar
ros2 topic hz /robot/pos
```

## Troubleshooting

Le robot ne bouge pas

1. **Vérifier que la simulation reçoit les commandes** :
   ```bash
   ros2 topic echo /robot/command
   ```
   Les valeurs doivent changer quand vous appuyez sur les touches.

2. **Vérifier les niveaux de log** :
   ```bash
   # Relancer simulation avec verbosité
   ROS_LOG_LEVEL=debug ros2 run simulation simulation
   ```

3. **Vérifier que les encodeurs bougent** :
   ```bash
   ros2 topic echo /robot/encoders
   # Les RPM doivent être non-zéro
   ```

La position ne s'actualise pas

1. Vérifier que `/robot/pos` est publié :
   ```bash
   ros2 topic echo /robot/pos
   ```

2. Vérifier les encodeurs :
   ```bash
   ros2 topic echo /robot/encoders
   ```

Le lidar ne détecte rien

1. Vérifier que le scan complet est publié :
   ```bash
   ros2 topic hz /robot/lidar
   # Doit être ~10 Hz
   ```

2. Vérifier la distance des obstacles à la position du robot (à 400, 300 en pixels = 4m, 3m)

## Personnalisation

Ajuster les paramètres PID

Éditer `simulation.py` :

```python
# Paramètres PID pour le contrôle des roues
PID_KP = 0.5   # Augmenter pour plus de réactivité
PID_KI = 0.15  # Augmenter pour éliminer l'erreur statique
PID_KD = 0.1   # Ajouter pour amortir les oscillations
```

Changer la taille de la carte

```python
SCREEN_WIDTH = 1600   # Doubler la taille
SCREEN_HEIGHT = 1200
```

Puis ajuster les obstacles dans `create_map()` :

```python
pymunk.Segment(static_body, (x1, y1), (x2, y2), 5)  # Ajouter des murs
```

Ajouter du bruit aux capteurs

Dans `_update_encoders()` :

```python
import random
noise = random.gauss(0, 0.5)  # Bruit gaussien
self.current_rpms[i] = wheel.speed * conversion_factor + noise
```

Ajouter une simulation de latence

```python
import time
time.sleep(0.01)  # 10ms de latence
```

## Performance

Optimisations

1. **Réduire les rayons lidar** (si vous ne besoin pas de 360°) :
   ```python
   for i in range(0, 360, 2):  # Tous les 2°
   ```

2. **Réduire la fréquence de publication** :
   ```python
   self.create_timer(0.2, self.publish_sensors)  # 5 Hz au lieu de 10 Hz
   ```

3. **Réduire la fréquence physics** :
   ```python
   FPS = 5  # Au lieu de 10
   ```

## Notes d'Implémentation

### Cinématique du Robot

Le robot est un **robot omnidirectionnel à 4 roues** :
- Position du centre : (x, y, θ)
- 4 roues indépendantes : FL, FR, BR, BL
- Rayon des roues : 4cm
- Empattement : 15cm (avant-arrière et gauche-droite)

### Conversion RPM → Vitesse Linéaire

```
v (m/s) = RPM * 2π * WHEEL_RADIUS / 60
```

Pour WHEEL_RADIUS = 0.04m :
- 100 RPM = 0.419 m/s


## Support

Pour debug détaillé, activer les logs ROS :

```bash
export ROS_LOG_LEVEL=DEBUG
ros2 run simulation simulation
```

Ou depuis le code Python :

```python
self.get_logger().debug(f"Debug message: {value}")
self.get_logger().info(f"Info message: {value}")
self.get_logger().warn(f"Warning: {value}")
self.get_logger().error(f"Error: {value}")
```
