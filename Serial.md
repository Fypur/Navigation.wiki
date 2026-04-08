# Serial

Serial communication is done using the [robust serial](https://github.com/araffin/arduino-robust-serial) protocol, explained in this [article](https://medium.com/@araffin/simple-and-robust-computer-arduino-serial-communication-f91b95596788). Everything is implemented within the `serial.py` file.

Here are the chosen orders, their IDs and what they signify:
| Order | OrderID | Signification | Sent message |
| :--- | :--- | :--- |
| **HELLO** | 5 | Used to Ping the Arduino | Nothing |
| **ALREADY_CONNECTED** | 6 | Sent by the Arduino once connected | Nothing |
| **WHEELSPEEDS** | 7 | 4 Wheel speeds | 4 int16 between -255 and 255 |

Order IDs are counted from 5 instead of from 1 in order not to be confused with noise. Maybe a higher number should be chosen instead. Feel free to change them.
If you do change order IDs, make sure to update them BOTH in `serial.py` and within the arduino folder's `order.h`

getting your serial ports mapping is done by running:
```bash
ls -l /dev/serial/by-id/
```