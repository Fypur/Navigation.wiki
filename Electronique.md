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
The red and  black cables are linked up with the Romeo BLE Board (Arduino UNO) or the base board of the robot (Cherokey 4WD) on green slots with screws. These special slots are called motor controls. They're used instead of just connecting the pins to the motors because they can spit out more power and they include certain safeties to protect the electronics board when working with motors.


The encoder signals can be used to read off both the direction of rotation and the speed of rotation. The encoder outputs 11 pulses per revolution. However, the gear ratio of 21.3 must also be taken into account. The end result is 234.3 pulses per revolution.