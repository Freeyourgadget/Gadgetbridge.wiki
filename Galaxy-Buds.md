NOTE: support for this device is not yet merged in.

Support for the original Galaxy Buds (2019).

Supported:

- Battery readout and plotting (buds, this version does not report case battery values) 
- Find buds function
- Ambient mode
- Equelizer
- Lock touch
- Game mode (no idea if this works)


The protocol is partially described in [this document here](https://github.com/ThePBone/GalaxyBudsClient/blob/master/GalaxyBudsRFCommProtocol.md) in the [GalaxyBudsClient](https://github.com/ThePBone/GalaxyBudsClient) project.

The battery values are retreived based on this [python script](https://github.com/ThePBone/GalaxyBuds-BatteryLevel/blob/master/buds_battery.py). There is even a [Gnome Shell extension](https://github.com/sidilabs/galaxybuds-gnome-extension) for the buds and it uses the same python script, adding here just for completness. The most important find is this issue: https://github.com/ThePBone/GalaxyBudsClient/issues/8 , which describes why the methods used to retrieve the battery levels in the python script are different then those used in the protocol description. The [GalaxyBudsClient](https://github.com/ThePBone/GalaxyBudsClient) uses a special debug option to retrieve more data, thus the message_ids are different then the normal way of doing this. This is not important in Gadgetbridge as we only retrieve the battery values.

RFComm message [format](https://github.com/ThePBone/GalaxyBudsClient/blob/master/GalaxyBudsClient/Message/SPPMessage.cs).

[Command IDs](https://github.com/ThePBone/GalaxyBudsClient/blob/master/GalaxyBudsClient/Message/SPPMessagePrivate.cs).
