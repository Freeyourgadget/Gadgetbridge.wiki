# FitPro devices (M6 band)

The device used for the implementation was the M6 band (software version was 0.0.1 and no way to update) but very likely all bands as supported by the same protocol (likely by the FitPro app) will work. For this, their name will need to be added to Gadgetbridge. Currently, the M6 and M4 have been added.

This is an OK device for notifications, weather and occasional music control (it only has one button and no touch screen so the menu control is based on short and long taps). Steps counting massively adds steps, so one should not rely on it too much. Same with the heart data - the measurement are super... fun.

## Implemented Features:

- Discovery, pairing and initialization. During pairing, the user is asked whether to "pair" or not. This is Android pairing. This is typically better as it allows Gadgetbridge to re-connect in a better way, but during implementation, one of my devices did not work when it was paired.
- Set date time
- Get device info and battery info. On the fly battery notification doesn't seem to be supported, as well as charging indication.
- Messages, calls and app notifications with icons. It seems to accept UTF characters.
- Find band, find phone
- Reset (resets settings and steps) and unbind (same as reset plus says "unbinding") band (via Gb Debug reboot and reset)
- Alarms - 8 slots. Quick alarm settings from the [[Widget]] is supported and overwrites the #8 alarm slot.
- Weather with icons
- Media button events, mapped to `|< || >|`
- Camera buttons events received but not handled further. (In the future, these could be mapped to some custom actions, like take a photo, if we have support for it... This type of control seems to allow to prepare for a shot and then it fires with a wrist turn.)
- Heart rate fetching - fetches heartrate, pressure and SpO2. These values are just a joke... but they do get stored to the database. Only HR can be seen in the charts.
- Continuous heart rate - this setting doesn't seem to work on any of my versions but worked on a device with very similar protocol, so i kept this in.
- Fetch day step/distance/calories statistics (this is not per minute data) - is implemented in the code but the data is not used anywhere.
- Steps saving - the band provides steps in 5 minute chunks. This means that often after data fetching, few of the most recent data "seems missing" (the last few minutes). Steps, distance and calories are fetched, only steps are presented in the charts.
- Sleep saving - the band provides sleep (light sleep, deep sleep, awake) in 15 minute chunks.


## Implemented Settings:

- [x] Pairing with asking the user (of my two versions, each behave differently, see above)
- [x] User settings + step goal (weight, height, gender, goal and measurement unit (metric/imperial)
- [x] Activate display on lift
- [x] Inactivity warnings
- [x] Do not disturb
- [x] Sleep times
- [x] Continuous heart rate settings (doesn't seem to work on my bands, see above)
- [x] Wearing on left/right arm
- [x] Vibrations on/off
- [x] Notifications on/off
- [x] Language settings
- [x] Alarms + one-shot alarm from the widget (one shot overwrites the 8th alarm)

## Not implemented:

- [ ] Software update
- [ ] Watchface management
- [ ] Remote camera trigger


## Communication protocol

```
cd 00 2a 05 01 0c 00 0c 0000012d000000bb000018
|  |  |  |  |  |  |  |  |-- payload ->
|  |  |  |  |  |  |  |----- payload length low
|  |  |  |  |  |  |-------- payload length high
|  |  |  |  |  |----------- command
|  |  |  |  |-------------- delimiter/version
|  |  |  |----------------- command group
|  |  |-------------------- full length low
|  |----------------------- full length high
|-------------------------- header
```

The protocol seems to be a variation on a frequently used style of communication as seen in different bands inside Gadgetbridge.

- Wireshark dissector and a colorscheme for the FitPro communication protocol, available in the [Gadgetbridge-tools repo](https://codeberg.org/Freeyourgadget/Gadgetbridge-tools/fitpro).
- Frida script to list classes and get console log (could also be retrieved simply via adb) of 
the FitPro app, available in the [Gadgetbridge-tools repo](https://codeberg.org/Freeyourgadget/Gadgetbridge-tools/fitpro).
 - I have also found [this project](https://github.com/vanous/MFitX/blob/AntiGoogle/app/src/main/java/anonymouls/dev/mgcex/app/backend/LM517CommandInterpreter.kt) which seem to already fetch some stuff and do other things.
