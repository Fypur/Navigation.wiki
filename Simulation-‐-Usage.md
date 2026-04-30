# Guide d'Utilisation du Jumeau Numérique

## Démarrage Rapide

### 1. Build du projet
```bash
cd ~/Navigation/robot_ws
colcon build --packages-select msgs simulation robot
source install/setup.bash
```

### 2. Lancer la simulation seule
```bash
# Terminal 1 - Simulation (jumeau numérique)
ros2 run simulation simulation
```

Vous verrez une fenêtre pygame affichant :
- Le robot (carré blanc)
- Les murs (gris)
- Les obstacles (gris)
- Les rayons du lidar (vert)
- La position et les RPM actuels

### 3. Contrôler le robot (dans un autre terminal)
```bash
# Terminal 2 - Console interactive
ros2 run robot console
```

Puis utilisez les commandes :
```
z/s - avancer/reculer
q/d - tourner
a/e - strafer
```

## Scénarios d'Utilisation

### Scénario A: Pure Simulation (Recommandé pour développement)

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

### Scénario B: Navigation Autonome Simulée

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

### Scénario C: Simulation + Nodes Réels (Hybride)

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

**Avantages** :
- Teste l'intégration avec les vrais nœuds
- Diagnostic de problèmes

**Inconvénients** :
- Peut avoir des boucles de rétroaction
- Plus lent (sync entre multiples nœuds)

## Topics Clés à Monitorer

### Voir l'état en temps réel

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

### Voir la fréquence des topics

```bash
ros2 topic hz /robot/encoders
ros2 topic hz /robot/lidar
ros2 topic hz /robot/pos
```

## Troubleshooting

### Le robot ne bouge pas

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

### La position ne s'actualise pas

1. Vérifier que `/robot/pos` est publié :
   ```bash
   ros2 topic echo /robot/pos
   ```

2. Vérifier les encodeurs :
   ```bash
   ros2 topic echo /robot/encoders
   ```

### Le lidar ne détecte rien

1. Vérifier que le scan complet est publié :
   ```bash
   ros2 topic hz /robot/lidar
   # Doit être ~10 Hz
   ```

2. Vérifier la distance des obstacles à la position du robot (à 400, 300 en pixels = 4m, 3m)

## Personnalisation

### Ajuster les paramètres PID

Éditez `simulation.py` :

```python
# Paramètres PID pour le contrôle des roues
PID_KP = 0.5   # Augmenter pour plus de réactivité
PID_KI = 0.15  # Augmenter pour éliminer l'erreur statique
PID_KD = 0.1   # Ajouter pour amortir les oscillations
```

### Changer la taille de la carte

```python
SCREEN_WIDTH = 1600   # Doubler la taille
SCREEN_HEIGHT = 1200
```

Puis ajuster les obstacles dans `create_map()` :

```python
pymunk.Segment(static_body, (x1, y1), (x2, y2), 5)  # Ajouter des murs
```

### Ajouter du bruit aux capteurs

Dans `_update_encoders()` :

```python
import random
noise = random.gauss(0, 0.5)  # Bruit gaussien
self.current_rpms[i] = wheel.speed * conversion_factor + noise
```

### Ajouter une simulation de latence

```python
import time
time.sleep(0.01)  # 10ms de latence
```

## Performance

### Optimisations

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

## Cas de Test

### Test 1: Mouvement basique
```bash
ros2 run simulation simulation
ros2 run robot console

# En console : z (avancer), puis s (reculer)
# Le robot doit bouger en avant/arrière dans la fenêtre
```

### Test 2: Rotation
```bash
# En console : q (tourner), e (tourner)
# Le robot doit pivoter
```

### Test 3: Obstacle avoidance
```bash
ros2 run simulation simulation
ros2 run robot automatic

# En console : auto_enable on, auto_goal 2 2
# Le robot doit contourner les obstacles
```

### Test 4: Odometry vs réalité
```bash
# Terminal 1
ros2 run simulation simulation

# Terminal 2
ros2 topic hz /robot/pos /robot/encoders

# Le robot doit avoir la même position en simulation et en odometry
```

## Fichiers Importants

- `src/simulation/simulation/simulation.py` - Jumeau numérique principal
- `src/simulation/simulation/robot.py` - Modèle physique du robot (Pymunk)
- `src/robot/robot/control.py` - Nœud control (pour référence)
- `src/robot/robot/localization.py` - Nœud localization (pour référence)
- `src/robot/robot/automatic.py` - Navigation autonome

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

### Simulation vs Réalité

| Aspect | Simulation | Réalité |
|--------|-----------|---------|
| Temps | Déterministe | Variable |
| Physique | Pymunk 2D | Réel 3D |
| Bruit | Aucun (optionnel) | Beaucoup |
| Latence | ~0ms | ~50-100ms |
| Erreurs | Théorique | Batterie, usure, etc. |

La simulation est **parfaite** pour le développement et les tests d'algorithmes.
Pour des tests de robustesse, ajouter du bruit et de la latence.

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
