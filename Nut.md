The devices are very similar to the [iTag series](https://codeberg.org/Freeyourgadget/Gadgetbridge/wiki/iTag). Gadgetbridge does **not support** these devices at the moment. 

There are various models available called "Nut Nutale", "Nut Find3", "Nut Mini"  and  "Nut Smart", there's also probably a "Nut Find2". The devices might also be sold under the names of "Nut Find 3", "Nutale Focus" and "NutMini".

As with the iTag series, the Nut devices function as low-powered BLE beacons with the option to make sound and/or flash lights to locate the thing they're attached to. 

Purchasing of these devices **is not recommended**. They do not use standard methods for providing the needed functionality and without Gadgetbridge's support, the devices require sign-up to use the official app. There's also the issue of account-based DRM, the devices get locked to a single account and have no official way of reuse. The price is also extraorbitant when iTag devices are 5-10x cheaper.

The OTA firmware images `firmware_sys.hex` or `firmware_sys.zip` use the AES key `16e92d2456e3d7a5`, "standard" Nordic DFU is used for firmware upload.


### Nut Mini

Based on the nRF51802 MCU.

UUIDs used to communicate with the device:
```
   00001530-0000-1000-8000-00805f9b34fb
   00001802-0000-1000-8000-00805f9b34fb
   00001803-0000-1000-8000-00805f9b34fb
   0000180a-0000-1000-8000-00805f9b34fb
   0000180f-0000-1000-8000-00805f9b34fb
   00002902-0000-1000-8000-00805f9b34fb
   00002a06-0000-1000-8000-00805f9b34fb
   00002a19-0000-1000-8000-00805f9b34fb
   00002a26-0000-1000-8000-00805f9b34fb
   00002a27-0000-1000-8000-00805f9b34fb
   00002a29-0000-1000-8000-00805f9b34fb
   0000ff00-0000-1000-8000-00805f9b34fb
   0000ff01-0000-1000-8000-00805f9b34fb
   0000ff02-0000-1000-8000-00805f9b34fb
   0000ff05-0000-1000-8000-00805f9b34fb
   0000ffe0-0000-1000-8000-00805f9b34fb
   0000ffe1-0000-1000-8000-00805f9b34fb
```