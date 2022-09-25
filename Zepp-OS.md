# Zepp OS

This page lists the current known issues and missing features for Zepp OS devices. This includes:

- Mi Band 7 and above
- Amazfit GTS 3 / GTR 3 and above

### Known Issues

- 3rd party realtime HR access is not working, even with the official app
- Find device does not work through DND - #2804
- Music info is unstable - #2846
- Calendar events sometimes get out of sync
- Weather only works for a single location (GB does not support multiple locations at the moment)
- Notification icons for work profile applications do not work
- Notification icons require high MTU (enable in device settings)
- Sunrise and sunset do not match weather location
- Firmware upgrades may fail to transfers if there is not enough space (Reply from band: 10d347)
  - A workaround can be to delete some watchfaces

### Missing Features

- Activity Sync
  - Fetch recorded activity, sleep and workout data - #2837
  - Stress Sync - #2712
  - SPO2 Sync
- Heartrate manual measurement from phone
- Female Health / Cycle Tracking
- World Clocks
- Silent Mode
  - Protocol implemented, but needs some work - #2698
- Updating reminders database when requesting from band
