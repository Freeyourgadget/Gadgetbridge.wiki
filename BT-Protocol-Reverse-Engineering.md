---
gitea: none
include_toc: true
---
# Reverse Engineering Bluetooth Communication
This should give some ideas and hints how to decode the bluetooth protocol used by a gadget.

## TODO
Improve writing/information.
Some pictures would be really nice to illustrate the procedure.

## Helpful Tools
- [BLE Explorer](https://f-droid.org/packages/org.ligi.blexplorer)
- [BLE Monitor](https://android.izzysoft.de/repo/apk/com.huc.android_ble_monitor)
- [nRF Toolbox](https://github.com/NordicSemiconductor/Android-nRF-Toolbox) ([on Play Store](https://play.google.com/store/apps/details?id=no.nordicsemi.android.nrftoolbox&hl=en&gl=US))
- [nRF Connect](https://www.nordicsemi.com/Software-and-tools/Development-Tools/nRF-Connect-for-mobile)
- [Wireshark](https://www.wireshark.org/) *Network protocol analyzer*
- [Frida](https://frida.re/docs/android/) Dynamic instrumentation toolkit for developers, reverse-engineers, and security researchers. Do note, that in order to know what functions to hook into, you need to list them first. See [this proof of concept code](https://codeberg.org/Freeyourgadget/Gadgetbridge-tools/src/branch/main/fitpro/frida) which is doing exactly that. Other way would be de-compiling the original app APK which [might not be legal](https://stackoverflow.com/questions/9674557/is-it-legal-to-decompile-an-apk-and-use-part-of-its-code-in-your-app) and thus is not adviceable.

## Helpful articles
- https://www.instructables.com/Reading-Values-From-a-BLE-Device-Using-CSR1010-and/
- https://medium.com/@arunmag/my-journey-towards-reverse-engineering-a-smart-band-bluetooth-le-re-d1dea00e4de2
- https://medium.com/@arunmag/how-i-reverse-engineered-and-exploited-a-smart-massager-ee7c9f21bf33
- https://reverse-engineering-ble-devices.readthedocs.io/en/latest/index.html
- https://braincoke.fr/blog/2021/03/android-reverse-engineering-for-beginners-frida/#about-frida
- https://yasoob.me/posts/reverse-engineering-android-apps-apktool/
- https://yasoob.me/posts/reverse-engineering-nike-run-club-using-frida-android/
# Android's Bluetooth Logging (BT Snoop)

The most simple approach to "decode" the protocol would be sniffing packets sent by the original app.
Android comes with a function to log all incoming and outgoing BT packets.

In order to capture the Bluetooth traffic, open Android's "Settings" -> "Developer options" and check "Enable Bluetooth HCI snoop log". Then perform the action that you want to capture. After doing that, uncheck the option again.

The logging process (on Android 10) requires the following steps:
1. Enable developer options on your device
2. Enable adb on your device
3. Enable Bluetooth HCI snoop log
4. Toggle Bluetooth for logging to take effect
5. Use original vendor app to connect to you your device, fire some commands

**Note**: On some devices/Android versions the Bluetooth snoop log might be stored in a different location (e.g. `/sdcard/Android/data/btsnoop_hci.log` for a Samsung Galaxy S5). If you cannot find the log file, you can find out the correct path with (ADB must be installed):

`adb shell cat /etc/bluetooth/bt_stack.conf | grep BtSnoop`

See [here](https://stackoverflow.com/questions/28445552/bluetooth-hci-snoop-log-not-generated#30352487) for further details.

Alternatively, you can dump BT log by `adb shell dumpsys bluetooth_manager`:
- Copy bugreport including BT log to PC `adb bugreport` or by `adb pull data/misc/bluetooth/logs/btsnoop_hci.log`  
- **Paths can vary depending on device / android version. adb needs to run as root (`adb root`) to access /data**
- Find the log in the .zip package if you choose the bugreport way 
- You will find the logfile at `/sdcard/btsnoop_hci.log`.

## Getting bt_snoop on LOS

While the above explanations are correct, getting the bt_snoop easily is a critical skill and should be as fast as possible. Pulling data with `adb bugreport`, extracting the bt_snoop or even generating it with `pybtsnooz.py` takes a very long time and can often result in files which actually do not contain required data. Getting the bt_snoop is super easy on a rooted phone or an open ROM, like LOS, which actually provides rooted adb access directly (no installation of super su needed) in the Developer options in settings:

- enable Developer options
- enable Bluetooth HCI snoop log
- enable Rooted debugging
- enable root adb with `adb root` on the computer
- get the log with `adb pull /data/misc/bluetooth/logs/btsnoop_hci.log btsnoop.log`

To reset the log, simple erase it on the phone

- `adb shell rm /data/misc/bluetooth/logs/btsnoop_hci.log`
- disable/enable bluetooth and then pull a new log

## Getting live bt_snoop data with Wireshark

Wireshark has support for live bt_snoop capture. This seems to work even on phones without root or adb root. Make first sure that bt_snoop logging is enabled:

- enable Developer options
- enable Bluetooth HCI snoop log
- Connect the phone with your computer over USB cable
- start Wireshark and in the menu → Capture, select Refresh interfaces
- select the newly visible Android Bluetooth Btsnoop
- profit :)

Image of the Capture Btsnoop interface:

<a href="raw/images/bt_snooping/btsnoop_wireshark.png"><img src="images/bt_snooping/btsnoop_wireshark.png" height="200"></a>

On newer versions of Android the btsnoop port (8872) is not opened regardless of the option in Developer Options, so Wireshark won't detect it automatically. To check that this is the case use `adb shell nc localhost 8871`. As a workaround you can manually redirect the BtSnoop log into the port using the following command (copied [from here](https://wejn.org/2021/04/streaming-bluetooth-capture-to-wireshark-without-btsnoop-net/)):

```
adb shell su -c "'nc -s 127.0.0.1 -p 8872 -L system/bin/tail -f -c +0 data/misc/bluetooth/logs/btsnoop_hci.log'"
```

## Wireshard dissectors

Wireshark offers the possibility to define dissectors which can highlight some data, filter them, calculate them, for further analysis. See some [examples of dissectors here](https://codeberg.org/Freeyourgadget/Gadgetbridge-tools).

# Working with the data

## Collecting Basic Information
By using a BLE scanner (listed above), basic information like BT MAC address, supported GATT services and ATT layer communication can already be collected. Also, collect the bt_snoop data as per above.

## Analyze Logs, generic approach

Now that we have the log we can use wireshark to read and analyze the data.

1. Open the btsnoop_hci.log you just pulled with wireshark
2. It is a good idea to see timestamp of the packets, you can do this by right clicking on the columns and enabling Time. Then, in the menu → Edit → Preferences → Appearance → Columns → Time → double click on the Type and choose the required time format, typically one of the UTC (UTC date, as YYYY....).
3. Things can be made more clear by making use of Wireshark's great filtering capabilities. For example it may be good to only check packets from smartphone to gadget at first. This can be easily achieved by adding a filter `bluetooth.dst == 78:02:xx:xx:xx:xx` with the MAC address of your gadget (which you've found earlier by using nRF). 
4. Now you need a starting point. If you can link one easy command with it's packet you're nearly done. You could probably use the "find-my-device" command of the original vendor that lets your gadget vibrate. By firing this command often enough you may see an abnormality in the packet log with many similar packets.
5. Once found a simple command and its associated packet you can use it as "marker". Make use of the packet colorization function and set up a rule for this marker packet. (e.g. `btatt contains ab:00:00:00:01:02:07:01`).
6. Fire a couple marker commands, then a command you want to know the packet for and afterwards some marker commands again. By varying the amount of markers you can easily differentiate between the different unknown commands.

Once you found the first functions and its associated command bytes it makes to check the existing Gadgetbridge sources. It's really likely someone already uses this protocol (Or at least a similar version). That can make things a lot easier.

## Following the data

1. In Wireshark, set a filter to `btatt`, to only see the data flow and not all other stuff
2. Find the place, where the phone did some action, to set something on the device (or the other way)
3. Look at the `handle` and `value` in the Bluetooth Attribute Protocol tree:
 
```
Bluetooth Attribute Protocol
    Opcode: Write Command (0x52)
    Handle: 0x0038 (Anhui Huami Information Technology Co., Ltd.: Unknown)
    Value: 06140001
```

4. This gives you the characteristics and the data value.

## Isolate parts of the captured data

In order to analyze data capture it is useful to isolate specific portion of the snoop. Here is one of the ways to do this. Basic capturing and exporting knowledge as describe above is presumed.

1. Start the app in question, connect it to your band, go to the screen where you will want to perform the action of interest, wait for all syncing to happen.
2. Capture the bt_snoop, open it in wireshark, go to last line and note the line number.
3. In the app, now perform the action of your interest, do only minimal actions, no screen switching etc.
4. Capture the bt_snoop, open it in wireshark. Go to line number as noted in step \#2. Select all lines from here down (Shift + arrow down). (You might like to first apply the `btatt` filter, to only list relevant lines).
5. Export only these lines via wireshark `menu` → `Export specific packets` → Choose `Export as Symbian OS btsnoop`, `Selected packets only`

This now gives you only the performed action captured as bt_snoop. It seems, that MAC addresses are now reset to 00:00. This is not a bad thing in order to be able to share it.
