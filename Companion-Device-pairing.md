On phones running Android 8.0 (API level 26) and higher, it's possible to use companion device pairing. After the device is paired using this method, the device can leverage the `REQUEST_COMPANION_RUN_IN_BACKGROUND` and `REQUEST_COMPANION_USE_DATA_IN_BACKGROUND` permissions to start the app from the background. This provides a big stability benefit to Gadgetbridge. Read more about background service stability [here](https://codeberg.org/Freeyourgadget/Gadgetbridge/wiki/Failed-to-start-background-service).

Currently not implemented, but there's the possibility to use companion device pairing to perform a Bluetooth (or Wi-Fi) scan of nearby devices, without requiring the `ACCESS_FINE_LOCATION` or `BLUETOOTH_ADMIN` permission. This would minimize the number of permissions needed by your app and is more privacy-friendly for users.

You might use this method of pairing devices for initial configuration of a BLE-capable smart watch, for example. See more details here: https://developer.android.com/guide/topics/connectivity/companion-device-pairing

To utilize this in Gadgetbridge, you must re-pair your device. Simply disconnect it (long tap the device in Gadgetbridge Control Center), then press the <img src="images/pairing/plus.jpg" alt="plus icon" width="20"> icon, see the device listed (it might say Already bonded), tap it and follow the process. See step by step:

* Disconnect first:

<img src="images/pairing/pairing-01.jpg" alt="disconnect" width="200">

* Disconnected:

<img src="images/pairing/pairing-02.jpg" alt="disconnected" width="200">

* Tap the <img src="images/pairing/plus.jpg" alt="plus icon" width="20"> and select device in the list:

<img src="images/pairing/pairing-03.jpg" alt="list" width="200">

* Follow the process:

<img src="images/pairing/pairing-04.jpg" alt="pairing" width="200">

* Select OK on the Link question:

<img src="images/pairing/pairing-05.jpg" alt="linking" width="200">

