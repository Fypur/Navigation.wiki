LIDAR OUTPUT : 
 - Possibles types de donnees :
      - Distance (mm) : Distance courante mesurée entre le corps rotatif du LIDAR et le point de l'obstacle le plus proche
      - Angle (degre entre 0 et 360) : Angle de la direction courante relative à l'orientation du LIDAR
      - Start Signal (valeur booleenne) : Flag d'un nouveau tour de scan 
      - Checksum
 - Format du flux de données : 

   |0|(d[n-1], theta[n-1]) , |0|(d[n], theta[n]), |1|(d[0], theta[0]), |0|(d[1], theta[1]) ...
                                                  || Flag du nouveau tour

Format des données recues par l'Arduino : 

Ordre (Type) | Données attendues (Payload) | Description

-     MOTOR | 4 x int8_t (1 octet chacun) | Définit la vitesse des 4 moteurs : Avant-Droit, Avant-Gauche, Arrière-Droit, Arrière-Gauche.
- SERVO | 1 x int16_t (2 octets) | Définit la position angulaire du servomoteur avant.
- STOP | Aucun | Arrête immédiatement tous les moteurs.
- RESETENC | Aucun | Remet à zéro les compteurs des codeurs de roues.
- ULTRASONIC | Aucun | Déclenche une mesure de distance et demande le renvoi du résultat.
- CURRENT | Aucun | Demande le renvoi de la moyenne actuelle de consommation électrique.

