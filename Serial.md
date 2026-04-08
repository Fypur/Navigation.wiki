## Docs
Serial communication is done using the [robust serial](https://github.com/araffin/arduino-robust-serial) protocol, explained in this [article](https://medium.com/@araffin/simple-and-robust-computer-arduino-serial-communication-f91b95596788). Everything is implemented within the `serial.py` file on the raspberry pi side, whilst it is implemented within `orders.h` `serial.cpp` and `main.cpp`. Examples of the protocol can be found within the robust serial repository.

## Chosen Orders
Here are the chosen orders, their IDs and what they signify:
| Order | Order ID | Signification | Sent message |
| :--- | :--- | :--- | :--- |
| **HELLO** | 5 | Used to Ping the Arduino | Nothing |
| **ALREADY_CONNECTED** | 6 | Sent by the Arduino once connected | Nothing |
| **WHEELSPEEDS** | 7 | 4 Wheel speeds | 4 int16 between -255 and 255 |

Order IDs are counted from 5 instead of from 1 in order not to be confused with noise. Maybe a higher number should be chosen instead. Feel free to change them. If you do change order IDs, make sure to update them BOTH in `serial.py` and within the arduino folder's `order.h`.

## Finding serial ports

Getting your serial ports mapping is done by running:
```bash
ls -l /dev/serial/by-id/
```

## Working with WSL2

This is section details what you need to do if you want to work with WSL2 and want to run your python code on your computer to simulate a Raspberry pi. By default WSL2 doesn't see the USB ports plugged in your computer. You need to forward them on a windows terminal:
- Open a terminal with admin access
- type `usbipd list`
    - You should see a list of all usbs plugged into your computer, take a look at the BusID which one you want to forward over to WSL. These normally look like 2-2 or 2-3.
- type, replacing FOUND_BUS_ID with the bus id you want to forward over (like "2-2" or "2-3")
```bash
usbipd bind --busid FOUND_BUS_ID
usbipd attach --wsl --busid FOUND_BUS_ID
```
- Your serial connection should be forwarded over to WSL2 !
- To check everything works, within WSL2 you can install usbutils by running `sudo apt-get install usbutils` and run the command `lsusb`. You should see the usb you plugged in appear like so:

```bash
> lsusb
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
Bus 001 Device 004: ID 2341:0043 Arduino SA Uno R3 (CDC ACM)
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
```

⚠️ Everytime you unplug and plug again the USB into your computer, you need to rerun
```bash
usbipd attach --wsl --busid FOUND_BUS_ID
```