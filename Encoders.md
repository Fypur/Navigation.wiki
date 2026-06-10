## Encoder Lecture

### sliding average

### pigpio

## Raspi Pin Map


| Position | Signal A GPIO Pin | Signal B GPIO Pin |
| :--- | :--- | :--- |
| Front Left | 17 | 27 |
| Front Right | 20 | 21 |
| Back Right | 19 | 26 |
| Back Left | 2 | 3 |

![GPIO Pin Map](https://www.raspberrypi.com/documentation/computers/images/GPIO.png?hash=335edaa0c254546813319d80556f842f)


## Initial Software-Based Drive Correction via Polynomial Regression

We did this initially but it is not really important nowadays in order to operate the robot, feel free to read this paragraph though in order to understand what we did initially to correct drift.

The robot initially exhibited a significant drift to the left because identical PWM signals resulted in varying wheel RPMs. To correct this, we [profiled the motor performance](https://docs.google.com/spreadsheets/d/10tjVdNmvFw78Esv9ruTor67rxDjw4UTeTHwLq8nGMzs/edit?gid=1785293800#gid=1785293800) by measuring the actual RPM of each wheel across a range of speeds (40–255).

In control.py, we implemented 4th-degree or lower polynomial functions for each motor to map input speed (between 60 and 240) to expected RPM. Since the Front Right wheel was identified as the slowest, it serves as our baseline. When a movement command is issued, the system:
- Calculates the potential RPM of the Front Right wheel at the requested speed.
- Uses the find_matching_wheel_speed function to determine the specific PWM values required for the other three motors to match that target RPM.

For example, a requested speed of 200 for the Front Left wheel is remapped (to approximately 186) to synchronize its output with the Front Right. This normalization ensures the robot maintains a straight trajectory in both forward and reverse directions.