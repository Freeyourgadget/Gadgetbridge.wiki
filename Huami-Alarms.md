## Alarms

At this point, alarms are only synced from Gadgetbridge to the device, so existing alarms on device set for example via MiFit, do not apper in Gadgetbridge. As of release 0.40.1, bi-directional syncing and marking as unused is also available, see details below.

### Alarms database syncing

The Alarm database in Gadgetbridge is updated during Bluetooth connect - information about alarms is pulled from the band/watch. Only alarms' status can be retrieved, but not their times.


### Enabling/disabling alarms in the gadget

When alarms are enabled/disabled on the device, info is pushed to Gadgetbridge either right away (while connected) or on next connect (as per above).


### Marking alarms as unused in Gadgetbridge

Alarms disabled via Gadgetbride are also sent to the device, which can make it a bit confussing and cluttered especially on smaller screen bands (MB3, MB4...), but it is beneficial on devices, where alarms can be enabled/disabled on the device itself (Bip, MB4). To hide unused alarms, alarms can be set as *unused*, via **long tap** on the alarm in the alarm list. These alarms are then not shown in the device.

#### Known limitations

When the Alarms activity in Gadgetbridge is open and some changes are done to the Alarms on the watch, the Alarms activity is not being updated.... so if you open the Alarms screen in Gadgetbridge and make changes AND at the same you edit alarms on the device, upon leaving the Alarms screen in Gadgetbridge, the watch/band will be updated/overwritten by the info from Gadgetbridge. This is solved in master, will be out in next release (0.40.2).

