# Bluetooth Intent API

This API allows controlling Bluetooth connection via Intents. It must be enabled explicitely in the Settings, by checking the "Bluetooth Intent API" setting.

## Device Connection

When a device is connected, the following Intent is broadcasted:
- **Action:** `nodomain.freeyourgadget.gadgetbridge.BLUETOOTH_CONNECTED`
- **Extra:** `EXTRA_DEVICE_ADDRESS`, containing the device address

In order to trigger a device connection from other app:

```bash
adb shell am broadcast \
    -a "nodomain.freeyourgadget.gadgetbridge.BLUETOOTH_CONNECT" \
    -e "EXTRA_DEVICE_ADDRESS" "xx:xx:xx:xx:xx"
```
