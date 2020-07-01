# Reverse Engineering Bluetooth Communication
This should give some ideas and hints how to decode the bluetooth protocol used by a gadget.

## TODO
Improve wrinting/information.
Some pictures would be really nice to illustrate the procedure.

## Helpful Tools
* [nRF Connect](https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-mobile) *Powerful generic Bluetooth Low Energy scanning and exploration tool*
    * Scanning for devices
    * Detecting supported GATT services
    * Reading/writing of characteristics for quick testing
* [Wireshark](https://www.wireshark.org/) *Network protocol analyzer*

## Part 1: Collecting Basic Information
By using **nRF Connect**, basic information like BT MAC address and supported GATT services can already be collected.

## Part 2: Sniff Original Data Packets
The most simple approach to "decode" the protocol would be sniffing packets sent by the original app.
Android comes with a function to log all incoming and outgoing BT packets.

The logging process (on Android 10) requires the following steps:
1. Enable developer options on your device
2. Enable adb on your device
3. Enable Bluetooth HCI snoop log
4. Toggle Bluetooth for logging to take effect
5. Use original vendor app to connect to you your device, fire some commands
6. Dump BT log by `adb shell dumpsys bluetooth_manager`
7. Copy bugreport including BT log to PC `adb bugreport` or by `adb pull data/misc/bluetooth/logs/btsnoop_hci.log` **Paths can vary depending on device / android version**
8. Find the log in the .zip package if you choose the bugreport way 

## Part 3: Analyze Logs
Now that we have the log we can feed wireshark.

1. Open the btsnoop_hci.log you just pulled with wireshark
2. Things can be made more clear by making use of Wireshark's great filtering capabilities. For example it may be good to only check packets from smartphone to gadget at first. This can be easily achieved by adding a filter `bluetooth.dst == 78:02:xx:xx:xx:xx` with the MAC address of your gadget (which you've found earlier by using nRF). 
3. Now you need a starting point. If you can link one easy command with it's packet you're nearly done. You could probably use the "find-my-device" command of the original vendor that lets your gadget vibrate. By firing this command often enough you may see an abnormality in the packet log with many similar packets.
4. Once found a simple command and its associated packet you can use it as "marker". Make use of the packet colorization function and set up a rule for this marker packet. (e.g. `btatt contains ab:00:00:00:01:02:07:01`).
5. Fire a couple marker commands, then a command you want to know the packet for and afterwards some marker commands again. By varying the amount of markers you can easily differentiate between the different unknown commands.

Once you found the first functions and its associated command bytes it makes to check the existing Gadgetbridge sources. It's really likely someone already uses this protocol (Or at least a similar version). That can make things a lot easier.