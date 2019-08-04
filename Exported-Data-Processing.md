### Extracting CSV Data from the SQLite Database

The Gadgetbridge activity database can be exported to SQLite format to extract its data for further analysis.

Under the main menu, go to `Database management`. Exported data will be in the `Gadgdetbridge` file under a directory shown on the screen.

For this example we'll assume the file to be `/storage/emulated/0/Android/data/nodomain.freeyourgadget/files/Gadgdetbridge`.

This shows how to access the database from Debian GNU/Linux 9, the `sqlite3` and `android-tools-adb` packages are required.

To list all tables in the database:

```
$ adb shell
OnePlus3:/ $ su
OnePlus3:/ # cd /storage/emulated/0/Android/data/nodomain.freeyourgadget.gadgetbridge/files
OnePlus3:/ # sqlite3 Gadgetbridge
SQLite version 3.19.4 2017-08-18 19:28:12
Enter ".help" for usage hints.
sqlite> .table

ACTIVITY_DESCRIPTION            NOTIFICATION_FILTER           
ACTIVITY_DESC_TAG_LINK          NOTIFICATION_FILTER_ENTRY     
ALARM                           PEBBLE_HEALTH_ACTIVITY_OVERLAY
BASE_ACTIVITY_SUMMARY           PEBBLE_HEALTH_ACTIVITY_SAMPLE 
CALENDAR_SYNC_STATE             PEBBLE_MISFIT_SAMPLE          
DEVICE                          PEBBLE_MORPHEUZ_SAMPLE        
DEVICE_ATTRIBUTES               TAG                           
HPLUS_HEALTH_ACTIVITY_OVERLAY   USER                          
HPLUS_HEALTH_ACTIVITY_SAMPLE    USER_ATTRIBUTES               
ID115_ACTIVITY_SAMPLE           XWATCH_ACTIVITY_SAMPLE        
MI_BAND_ACTIVITY_SAMPLE         ZE_TIME_ACTIVITY_SAMPLE       
NO1_F1_ACTIVITY_SAMPLE          android_metadata 
```

To export to CSV:

```
sqlite> .headers on
sqlite> .mode csv
sqlite> .output out.csv
sqlite> select * from BASE_ACTIVITY_SUMMARY;

```

Reference: [SO](http://stackoverflow.com/questions/5776660/export-from-sqlite-to-csv-using-shell-script).



