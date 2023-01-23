# Zepp OS

This page lists the current known issues and missing features for Zepp OS devices. This includes:

- [[Amazfit Band 7]]
- [[Amazfit GTR 3]]
- [[Amazfit GTR 4]]
- [[Amazfit GTS 3]]
- [[Amazfit GTS 4]]
- [[Amazfit GTS 4 Mini]]
- [[Amazfit T-Rex 2]]
- [[Mi Band 7]] (Xiaomi Smart Band 7)

### Known Issues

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

### Missing Features

- App integrations / app management
- Calendar: repeating events, event notification delay
- Camera remote (requires re-pairing through official app)
- Heartrate manual measurement from phone
- Music on device memory (needs Wi-Fi / Network Addon)
- Phone calls and contacts
- Silent Mode - #2698
- Route upload (not yet supported by official app)
- Shortcut cards (resident application settings)
- Updating reminders database when requesting from band

### Missing data syncs

- SPO2 Sync - #2712
- Stress Sync - #2712
- PAI Sync

### Missing integrations with built-in apps
- Alexa
- Female Health / Cycle Tracking
- Membership cards - #2953
- Morning Updates
- Sun & Moon
- To-Do List
- Voice memos (needs Wi-Fi / Network Addon)

