# Zepp OS

* [Huami Server Pairing](Huami-Server-Pairing)
* [Gadgetbridge Configuration](Configuration#mi-band--amazfit-specific-settings)
* [aGPS data for GPS chip](HUAMI-GPS)
* [Weather information](Weather)
* [Alarms](Huami-Alarms)
* [Custom watchface](Watchfaces)
* [Heart Rate 3rd party apps data sharing](Huami-Heartrate-measurement)

This page lists the current known issues and missing features for Zepp OS devices. This includes:

- [[Amazfit Band 7]]
- [[Amazfit GTR 3]]
- [[Amazfit GTR 3 Pro]]
- [[Amazfit GTR 4]]
- [[Amazfit GTS 3]]
- [[Amazfit GTS 4]]
- [[Amazfit GTS 4 Mini]]
- [[Amazfit T-Rex 2]]
- [[Mi Band 7]] (Xiaomi Smart Band 7)

### Implemented features

The following list includes all implemented features for Zepp OS devices. The actual supported features can vary for each device.

- Set time
- Activity sync (activity, sleep, workout)
- Canned Messages (Calls, SMS, Notifications). Request from band on connection.
- Alarms - Set / Request / Notification on change from band
- Calendar (create, delete, request events)
- Vibration Patterns (Set only, no request from band)
- User Info
- Camera remote
- Notifications
  - Send to band
  - Delete notifications on phone/band when deleted on the other
  - Calls
  - Answer phone calls on watch
  - Custom notification icons
  - Handle + ack notification replies from band
- Workout
  - Start/stop on phone when it starts/stops on band
  - Send GPS to band
- Reminders (set, request from band)
- Music
  - Music Info
  - Volume
  - Music buttons
- Device actions (fall asleep, wake up)
- Real-time heart rate
- Real-time steps
- Find Phone from band
  - Stop on band when stopped on phone
  - Toggle between ring / vibrate
- Battery Info (request, parse)
- Flash Watchfaces
- HTTP requests (we handle them selectively - for now only weather)
- Set and request all configs. Non-extensive list:
  - Display Items / Shortcuts
  - Heart Rate
    - High-accuracy sleep tracking
    - Sleep breathing quality
    - All-day HR measurement, with high and low alerts
    - Stress monitoring, relaxation reminders
    - All-day SPO2 monitoring / low SPO2 alert
  - Fitness goal / goal notification
  - Password
  - Language / react to change on band
  - Screen brightness / timeout
  - Screen On on notifications
  - Distance / temperature unit
  - Inactivity warnings (enabled, schedule, dnd, dnd schedule)
  - Lift wrist (mode, schedule, sensitivity)
  - Always on Display (mode, schedule)
  - Night mode (mode, schedule)
  - Do Not Disturb (mode, schedule)
  - BT connection advertisement
  - 3rd party realtime HR access
  - Activity monitoring
  - Auto-brightness
  - Always-on Display Style
  - Sound and Vibration
    - Alert tone
    - Cover to Mute
    - Volume
    - Vibrate for alerts
    - Crown vibration
    - Text to Speech
  - Workout detection (category, alert, sensitivity)
  - Keep screen on during a workout
  - GPS
    - Presets, bands, combination, satellite search
    - AGPS expiry reminder
    - AGPS updates
  - Sleep mode (sleep screen, smart enable)
  - Long press upper button
  - Short press lower button
  - Control center display items (swipe from top of screen)
  - Wearing direction
  - Offline Voice
- World Clocks
- Firmware upgrades
- Watchface upload
- Setting watchface from phone
- Application upload
- Morning Updates
- Shortcut cards (resident application settings)
- Route upload (GPX)
- Contact management

### Known Issues and limitations

- 3rd party realtime HR access is not working, even with the official app
- Music info is unstable - #2846
- Calendar events sometimes get out of sync
- Weather has limited support, due to GB limitations:
  - Only works for a single location
  - No tide support
  - No moon phases support
  - Not working on some devices (GTS3, GTR3, GTS4, GTR4)
- Notification icons require high MTU (enable in device settings)
- Sunrise and sunset do not match weather location
- Firmware upgrades may fail to transfers if there is not enough space (Reply from band: 10d347)
  - A workaround can be to delete some watchfaces
- Updating reminders database when requesting from band is not implemented
- Sleep data is sometimes off
- Logs from watch apps

### Missing Features

- App integrations / app management
- Calendar: repeating events, event notification delay
- Heartrate manual measurement from phone
- Music on device memory (needs Wi-Fi / Network Addon)
- Silent Mode - #2698
- Taking screenshots

### Missing data syncs

- SPO2 Sync (experimental feature)
- Stress Sync (experimental feature)
- Sleep SPO2
- PAI Sync (experimental feature)
- Resting HR (experimental feature)
- Max HR (experimental feature)
- Manual HR measurements (experimental feature)
- Breath rate (experimental feature)
- Body temperature

### Missing integrations with built-in apps

- Alexa (experimental feature)
- Female Health / Cycle Tracking
- Membership cards - #2953
- Sun & Moon
- To-Do List
- Voice memos (needs Wi-Fi / Network Addon)
- Sleep schedule

## Development

### Experimental Features

In order to enable experimental features, you can use the [[Intent-API]]:

```bash
adb shell am broadcast \
    -a "nodomain.freeyourgadget.gadgetbridge.action.SET_DEVICE_SETTING" \
    -e "device" "xx:xx:xx:xx:xx" \
    -e "key" "zepp_os_experimental_features" \
    -e "value" "true"
```

Current experimental features:
- Alexa
- SPO2 Sync
- Stress Sync
- PAI Sync
- Resting HR
- Max HR
- Manual HR measurements
- Breath rate
- Application Management
- Taking screenshots

### Decoding workout summary

The workout summary consists of 2 bytes containing the summary version, followed by a protobuf encoded payload.

You can decode it using the following, for version 0x0080:

```bash
cat null_summary.bin | \
    dd bs=1 skip=2 | \
    protoc --decode WorkoutSummary --proto_path ~/workspace/Gadgetbridge/app/src/main/proto huami.proto
```

### Changing the region

You can use the [[Intent-API#device-settings-intent-api]] to change the device region, by setting the `device_region` string preference (483ef27a4f6c5822bbb7ce415f952457d1248f4). The region should be a 2-letter code (eg. `de` for Germany).

The value defaults to `unknown`. The region affects some available preferences, such as alexa.