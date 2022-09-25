# Intent API

This page documents some of the Intent APIs available in Gadgetbridge.

## Bluetooth Intent API

This API allows controlling Bluetooth connection via Intents. It must be enabled explicitely in the Settings, by checking the "Bluetooth Intent API" setting.

### Device Connection

When a device is connected, the following Intent is broadcasted:
- **Action:** `nodomain.freeyourgadget.gadgetbridge.BLUETOOTH_CONNECTED`
- **Extra:** `EXTRA_DEVICE_ADDRESS`, containing the device address

In order to trigger a device connection from other app:

```bash
adb shell am broadcast \
    -a "nodomain.freeyourgadget.gadgetbridge.BLUETOOTH_CONNECT" \
    -e "EXTRA_DEVICE_ADDRESS" "xx:xx:xx:xx:xx"
```

## Device Settings Intent API

This API allows for device-specific settings to be set through Intents. It must be enabled explicitely per-device, in the device preferences secreen.

**Warning:** Given the low-level access of this feature, it has the potential for crashing Gadgetbridge, or even the device.

### Examples

Toggling AOD:

```bash
adb shell am broadcast \
    -a "nodomain.freeyourgadget.gadgetbridge.action.SET_DEVICE_SETTING" \
    -e "device" "xx:xx:xx:xx:xx" \
    -e "key" "always_on_display_mode" \
    -e "value" "always"
```

Setting an integer preference (eg. brightness):

```bash
adb shell am broadcast \
    -a "nodomain.freeyourgadget.gadgetbridge.action.SET_DEVICE_SETTING" \
    -e "device" "xx:xx:xx:xx:xx" \
    -e "key" "screen_brightness" \
    --ei "value" "100"
```
