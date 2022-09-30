# Shell Motorsport Racing Supercars

## Users:

- Normal and Turbo speed modes
- Lights On/Off
- Battery level 

## Joystick control:

<img src="./images/supercars.jpg" width="200" alt="SuperCars Control activity screen with joystick" />


## Developers:

Support for these remote controlled models has been done by capture/replay. Wireshark dissector for the protocol 
now exists [here](https://codeberg.org/Freeyourgadget/Gadgetbridge-tools/src/branch/main/supercars/wireshark).

NOTE: After implementing initial support by record/replay for this Bluetooth Low Energy Remote
Controlled cars, we found that there is an excellent write up and summary,
including the protocol and encryption,
[here](https://gist.github.com/scrool/e79d6a4cb50c26499746f4fe473b3768).


## Improvements 

- Send data as generated packets rather than replays.


- Run sending periodically. Right now ,if you wiggle a finger on the joystick, it sends periodically 😃

- Detect versions , as there's likely type of cars without the lights.