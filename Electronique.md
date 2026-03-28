The official docs for the wheels and the Romeo BLE Board can be found under the Documentation folder.
Here's the link for the docs of the actual base robot https://wiki.dfrobot.com/rob0102/

## Wheels Input/Output
The motors of the wheels have 6 inputs/outputs, with 6 wires with different colors:
- Red and black cable: control of the motor. More on this down below.
- Green cable: Ground Connection of the encoder, here you should make sure to connect all motors to the same ground point.
- Blue cable: Power supply of the encoder, here you have to carefull to never connect more than 5V.
- Yellow cable: Signal A of the encoder
- White cable: Signal B of the encoder

## Motor control:
The red and  black cables are linked up with the Romeo BLE Board (Arduino UNO) or the base board of the robot (Cherokey 4WD) on green slots with screws. These special slots are called motor controls. They're used instead of just connecting the pins to the motors because they can spit out more power and they include certain safeties to protect the electronics board when working with motors. The Cherokey 4WD (base of the robot) includes 4 of those pins but only 2 can be used independently (so if we wired all 4 wheels up to it, we wouldn't be able to control all 4 independently, but only control them in paris of 2). Therefore we use the two extra motor controls on the Romeo BLE Board.

The way the motors are actually controlled are through 2 special pins, the speed pin and the direction pin. The speed pin receives a PMW signal (using analogWrite in code) from the arduino representing a value between 0 and 255. It represents the actual speed of the wheels. The direction pin is set to HIGH or LOW (using digitalWrite in code) and it represents the direction the wheels are spinning.

On the Romeo Board, the speed and direction pins of both motors can be found on one of the corners of the card. For the motor control M1, the speed pin is the pin labeled as E1 (numbered 5), and the direction pin the one labeled as M1 (numbered 4). Be careful with those numbers since they DON'T correspond to the actual pins that you set on arduino. You need to connect them up to controlled pins (the green row of numbered pins). For the motor M2, the speed pin is E2 (numbered 6) and the direction pin M2 (numbered 7).

On the Cherokey Board, for the motor M1, the speed pin is D5:M1_PMW, and the direction pin D4:M1_EN. Same for the motor M2, speed pin is D6:M2_PMW, and the direction pin D7:M2_EN.

## Pin layout

## Extra comments

The front right wheel of the robot spins in the opposite direction as every other motor, probably because the robot's motor was put there that way. Therefore in the arduino code, when told to go forwards, this motor will spin backwards and vice-versa.


The encoder signals can be used to read off both the direction of rotation and the speed of rotation. The encoder outputs 11 pulses per revolution. However, the gear ratio of 21.3 must also be taken into account. The end result is 234.3 pulses per revolution.