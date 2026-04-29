If you want to work with the arduino, there's a few things that you need to know.

If you work with WSL2, you need to forward the usb port connected to the arduino from windows over to wsl2 so that the code can be transmitted. This can be achieved through typing in powershell:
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