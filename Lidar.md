 # Noeud Lidar - RPLidar C1
 
 Ce noeud fait le pont entre le driver officiel  Slamtec (rplidar-ros) et le reste
 de l'architecture ROS du robot.
 
 ## Pré-requis :
 Le driver C1 doit tourner en parallèle :
  `ros2 run rplidar_ros rplidar_node \`
      `--ros-args `
      `-p serial_port :=/dev/ttyUSB0`
      `-p serial_baudrate:=460800`
      `-p scan_mode := DenseBoost`
      `-p frame_id:=laser`

Ou via le launch file `robot_launch.py`

Paramètres ROS déclarés (modifiables) :
    - `min_distance` (float, defaut 0.05m) : distance min valide
    - `max_distance` (float, defaut 6.0m) : distance max valide
    - `obstacle_range` (float, defaut 0.5m) : seuil de publication /robot/lidar_obstacles   

## LIDAR OUTPUT : 
 - Possibles types de donnees :
      - Distance (mm) : Distance courante mesurée entre le corps rotatif du LIDAR et le point de l'obstacle le plus proche
      - Angle (degre entre 0 et 360) : Angle de la direction courante relative à l'orientation du LIDAR
      - Start Signal (valeur booleenne) : Flag d'un nouveau tour de scan 
      - Checksum
 - Format du flux de données : 

   |0|(d[n-1], theta[n-1]) , |0|(d[n], theta[n]), |1|(d[0], theta[0]), |0|(d[1], theta[1]) ...
                                                  || Flag du nouveau tour
