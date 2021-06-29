Pebble pairing can be very frustrating and there are many issues in our issue tracker about it. Recommendations vary from "You should NOT pair a BTLE device via Android's Bluetooth settings" to "Connect Pebble through Android Settings"... ¯\\_(ツ)_/¯


### Pairing a Pebble2

Instructions quoted from: https://codeberg.org/Freeyourgadget/Gadgetbridge/issues/2118#issuecomment-237690

Pre steps: remove phone from Pebble, remove Pebble from phone, turn bluetooth off and on, open GB, grant permissions, disable 'ignore already bonded devices'). Make sure Pebble related setting in Gadgetbridge are set as defaults, if you are not sure, backup your data and delete all data from Gadgetbridge to ensure clean settings.

* Connect Pebble through Android Settings
* Open GB
* Add device
* click on device (marked as already connected) but nothing happens
* Turn bluetooth on the watch off -> remove the phone from the watch -> turn BT on again
* Add device -> toast on GB -> toast on Pebble -> bonded! :)

Doesn't matter if CDM is enabled or disabled, works either way.


### Pairing a Pebble BTLE

Instructions quoted from https://codeberg.org/Freeyourgadget/Gadgetbridge/issues/1098#issuecomment-41052

You should **NOT** pair a BTLE device via Android's Bluetooth settings. If you already did so and ran into problems with it in Gadgetbridge (which you certainly will if you did), first step is to "forget the device" – that is the Pebble in Android's Bluetooth settings as well as the Android device in the Pebble's settings.

* set/keep the client only option enabled
* forget the Pebble (on the android device) and the android device (on the pebble)
* toggle bluetooth on both pebble and android
* add the pebble again (pressing the **+** button in Gadgetbridge)


### Pairing a Pebble OG

* disable Companion Pairing (experienced on Android 8)
* pair via Gadgetbridge's `Add device + button`
* do not select the LE Pebble but the "normal" Pebble in the list of found devices




