---
gitea: none
include_toc: true
---

## Sony WH-1000XM3

Support for the WH-1000XM3 ANC headphones from Sony.

### Supported features

- Ambient Sound Control
    - Off
    - Noise Cancelling
    - Wind Reduction
    - Ambient Sound
        - Volume level
        - Focus on Voice
- Sound Position Control
- Surround Presets
- Equalizer
    - Presets
    - Custom Presets 1/2
    - Manual Preset
- Audio Upsampling (DSEE HX)
- Touch sensor control panel
- Automatic Power Off
- Notification & Voice Guide On/Off

### Known Issues

- Modifying the manual / custom equalizer bands will switch to that preset, but the UI will not be updated

### Missing Features

- Disable settings when they are not relevant
    - Disable focus on voice when Ambient Sound is not selected
    - Disable volume level when Ambient Sound is not selected
    - Prevent Sound Position and Surround mode from being selected at the same time
    - Disable equalizer / sound position / surround mode when not in SBC codec
- Sound Quality Mode (SBC Codec / HD codecs)
- Function of NC/AMBIENT button
- Noise Canceling Optimizer
    - Trigger
    - Read atmospheric pressure
- Notification & Voice Guide Language (needs the language files to be uploaded to the headphones on change)
- Firmware updates
- Read information from device
    - All User Settings
    - Firmware version
    - Audio Codec
    - Battery level
