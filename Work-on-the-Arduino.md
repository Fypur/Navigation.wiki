If you want to work with the arduino, there's a few things that you need to know.

## Basic Setup

The code on the arduino was made using VSCode and PlatformIO. You can also probably use Arduino IDE. Make sure to select Arduino UNO.

## WSL2 Setup
In order to work with on the Arduino, you don't need to use WSL2 and can work directly on Windows. If you do need to work with WSL2 though (for example for testing serial communication), you need to forward the usb port connected to the arduino from windows over to wsl2 so that the code can be transmitted. This can be achieved through typing in powershell:
```bash
usbipd list
#Find the BUS-ID for the Arduino Uno, let's say for example it is 2-2
usbipd bind --busid 2-2
usbipd attach --wsl --busid 2-2
``` 

You can check everything worked fine by typing in wsl2 (after installing the lsusb package) : 
```bash
lsusb
```
and checking the arduino is in there.

## Encoder Hardware Configuration for Arduino

The encoders using the normal setup should be used by being plugged into the raspberry pi. If for some reason you want to utilize them with the Arduino (Romeo BLE board), the B signal (white wire) must be connected to a dedicated External Interrupt pin (specifically Pin 2 or Pin 3 on the Romeo BLE board).

The firmware utilizes a FALLING edge trigger, meaning the processor pauses its main loop to execute an Interrupt Service Routine every time the signal transitions from HIGH to LOW. This ensures high-precision pulse counting that cannot be achieved through standard digital polling.