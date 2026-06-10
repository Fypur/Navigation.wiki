## Official Documentation
All of these documentation files have been copied over to the Documentation folder of the repo just in case they're not available in the future.
- [Omniwheels Manual](https://joy-it.net/files/files/Produkte/COM-Motor06/COM-Motor06_Manual_2023-04-24.pdf)
- [Omniwheels Datasheet](https://joy-it.net/files/files/Produkte/COM-Motor06/COM-Motor06-Datasheet.pdf)
- [Cherokey 4WD (Base Robot)](https://wiki.dfrobot.com/rob0102/)
- [Romeo BLE Board (Arduino)](https://docs.rs-online.com/237c/0900766b8153d86a.pdf)

Following in a quick recap of what we learned using this documentation. This list isn't exhaustive.

## Wheels Input/Output
The motors of the wheels have 6 inputs/outputs, with 6 wires with different colors:
- Red and black cable: control of the motor. More on this down below.
- Green cable: Ground Connection of the encoder, here you should make sure to connect all motors to the same ground point.
- Blue cable: Power supply of the encoder, here you have to be careful to never connect more than 5V.
- Yellow cable: Signal A of the encoder
- White cable: Signal B of the encoder

## Motor control
The red and  black cables are linked up with the Romeo BLE Board (Arduino UNO) or the base board of the robot (Cherokey 4WD) on green slots with screws. These special slots are called motor controls. They're used instead of just connecting the pins to the motors because they can spit out more power and they include certain safeties to protect the electronics board when working with motors. The Cherokey 4WD (base of the robot) includes 4 of those pins but only 2 can be used independently (so if we wired all 4 wheels up to it, we wouldn't be able to control all 4 independently, but only control them in pairs of 2). Therefore we use the two extra motor controls on the Romeo BLE Board.

The way the motors are actually controlled is through 2 special pins, the speed pin and the direction pin. The speed pin receives a PMW signal (using analogWrite in code) from the arduino representing a value between 0 and 255. It represents the actual speed of the wheels. The direction pin is set to HIGH or LOW (using digitalWrite in code) and it represents the direction the wheels are spinning.

On the Romeo Board, the speed and direction pins of both motors can be found on one of the corners of the card. For the motor control M1, the speed pin is the pin labeled as E1 (numbered 5), and the direction pin the one labeled as M1 (numbered 4). Be careful with those numbers since they DON'T correspond to the actual pins that you set on arduino. You need to connect them up to controlled pins (the green row of numbered pins). For the motor M2, the speed pin is E2 (numbered 6) and the direction pin M2 (numbered 7).

On the Cherokey Board, for the motor M1, the speed pin is D5:M1_PMW, and the direction pin D4:M1_EN. Same for the motor M2, speed pin is D6:M2_PMW, and the direction pin D7:M2_EN.

## Pin layout
Certain pins have been assigned to control the speed and direction of each motors (by connecting them to their speed/direction pins). Here's a table detailing which control pins are linked to which speed/direction pins. These control pins are the ones you mess with in arduino.
| Motor Position | Direction Pin (Digital) | Speed Pin (PWM) |
| :--- | :---: | :---: |
| **Front Left** | 8 | 9 |
| **Front Right** | 7 | 6 |
| **Back Left** | 12 | 11 |
| **Back Right** | 4 | 5 |

##Direction
When setting the direction pin to HIGH, you are telling the robot to go backwards, when setting it to LOW, you are telling it to go forwards.

## Example
In the arduino code, if you want to spin the front right wheel backwards with a speed of 120, you would write
```c
digitalWrite(7, HIGH);
analogWrite(6, 120);
```
## Extra comments

The wheels often don't spin at all if their speed is set below 50, this is probably because there is too much friction and the robot doesn't exert enough torque. This is just a theory though.

The front right wheel of the robot spins in the opposite direction as every other motor, probably because the robot's motor was put there that way. Therefore in the arduino code, when told to go forwards, this motor will spin backwards and vice-versa.