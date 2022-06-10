If after a Restore from Titanium Backup Gadgetbridge does not start, this document describes how to revive it.

## Analysis
Checking with `adb logcat` you see one or more messages like

```
Failed to ensure /data/user/0/nodomain.freeyourgadget.gadgetbridge/files: mkdir failed: EACCES (Permission denied)
Cannot open database '/data/user/0/nodomain.freeyourgadget.gadgetbridge/databases/Gadgetbridge': Directory /data/user/0/nodomain.freeyourgadget.gadgetbridge/databases doesn't exist
Cannot open database '/data/user/0/nodomain.freeyourgadget.gadgetbridge/databases/Gadgetbridge': Unknown reason
SharedPreferenc: type=1400 audit(0.0:420): avc: denied { open } for name="nodomain.freeyourgadget.gadgetbridge_preferences.xml"
... open failed: EACCES (Permission denied)
```

Checking on-device, the directories do exist and seem to have the correct permissions – or even fixing the permissions does not help:

```
# ls -l /data/user/0/nodomain.freeyourgadget.gadgetbridge/databases
-rw------- 1 u0_a90 u0_a90   6533120 1970-01-01 01:24 ActivityDatabase
-rw------- 1 u0_a90 u0_a90     45656 1970-01-01 01:24 ActivityDatabase-journal
-rw-rw---- 1 u0_a90 u0_a90 111177728 2022-06-07 01:53 Gadgetbridge
-rw------- 1 u0_a90 u0_a90    140048 2022-06-07 01:53 Gadgetbridge-journal

# cat /data/system/packages.list | grep "nodomain.freeyourgadget.gadgetbridge"  | cut -d' ' -f2
10123

# chown -R 10123 /data/user/0/nodomain.freeyourgadget.gadgetbridge /data/user_de/0/nodomain.freeyourgadget.gadgetbridge
# restorecon -F -R /data/user/0/nodomain.freeyourgadget.gadgetbridge
# restorecon -F -R /data/user_de/0/nodomain.freeyourgadget.gadgetbridge
```

But opening the database sith `sqlite` works:

```
# sqlite3 Gadgetbridge 
SQLite version 3.28.0 2021-07-13 15:30:48
Enter ".help" for usage hints.
sqlite> .tables
ACTIVITY_DESCRIPTION                 NO1_F1_ACTIVITY_SAMPLE             
..
```

## Recovery
1. Uninstall GB completely
2. reinstall (either from F-Droid or via `adb install`), but **do not yet start the app!**
3. unpack and copy the missing non-empty data from your TitaniumBackup `*.tar.gz` file
    * `.external.nodomain.freeyourgadget.gadgetbridge/files` goes to `/sdcard/Android/data/nodomain.freeyourgadget.gadgetbridge/files`
    * `/data/data/nodomain.freeyourgadget.gadgetbridge/*` goes to `/data/user/0/nodomain.freeyourgadget.gadgetbridge/*` (only replace not yet existing directories which in your backup are non-empty, i.e. leave the cache dirs on device untouched). After having copied these, remember to `chown -R u0_a123:u0_a123` each of the copied directories, using the u0 name owning the `/data/user/0/nodomain.freeyourgadget.gadgetbridge` directory (i.e. not the `*_cache` one). This is only necessary for this location; ownership on the SD card is adjusted automatically
5. now start Gadgetbridge (it should start fine again).

If you restored to a device your device was paired to before, you should be done – and the device should pair fine. If you had to restore to a new device (e.g. as the old one broke), next we need to fix the pairing.

## Fix the pairing
TBD