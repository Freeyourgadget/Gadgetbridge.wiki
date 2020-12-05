## Heartrate measurement on MiBand/Amazfit

### Whole day HR measurement

You can set an interval of minimal HR checking:

- OFF
- Every minute
- Every 5 minutes
- Every 10 minutes
- Every 30 minutes
- Once an hour

And the band will take measurements at least once in this interval. If an activity is detected, more frequent measurements are taken, capturing the enire activity in detail. So it is often sufficient to use the `Once an hour` interval and the band will capture all your active time, plus one sample per hour during idle time.


### Sleep HR measurement

The Use heartrate sensor to improve sleep detection enables HR measurement when sleep was detected by the watch.

### Bluetooth Heart rate sensor

Some devices ([[Mi Band 2]], [[Mi Band 3]], [[Mi Band 4]], [[Mi Band 5]], [[Amazfit Bip]]) support acting as a BLE HR sensors. You can enable this feature in the Device specific settings: _3rd party realtime HR access_. Do note that this can contribute to very slightly higher energy consumption of the band/watch.

Once enabled, Gadgetbridge doesn't even need to be running and the data is still available via Bluetooth LE. For the Heart rate data to be actually measured and sent you need to either run an Activity on the band/watch or be in the Heartrate/Status screen (one time value only), or have [Whole day HR measurement](#whole-day-hr-measurement) enabled. Because the wholeday measurement detects activity automatically, once you get moving, HR measurements are taken frequently.

Note: As tested and prooved, in fact, the band/watch provides this HR data via BLE HR even if the settings is not enabled. This settings only changes if this feature is announced on BLE or not.


Some example known apps to work with these data:

- [OpenTracks](https://f-droid.org/packages/de.dennisguse.opentracks)
- [FitoTrack ](https://f-droid.org/packages/de.tadris.fitness)
- [BLE Explorer](https://f-droid.org/packages/org.ligi.blexplorer)
- [BLE Monitor](https://android.izzysoft.de/repo/apk/com.huc.android_ble_monitor)
- [nRF Toolbox](https://github.com/NordicSemiconductor/Android-nRF-Toolbox) ([on Play Store](https://play.google.com/store/apps/details?id=no.nordicsemi.android.nrftoolbox&hl=en&gl=US))


### Here is how you can see your HR in BLE Explorer

Once the sharing is enabled and activity is started on the device (or status screen on Bip is used) live data is visible in BLE Explorer, in the Heartrate section, first line (the 00002a37... characteristics). You must enable the notify toggle. GB does not need to run nor be connected anymore, the sensor remains available but you must keep the activity running, for fresh data to be sent.
