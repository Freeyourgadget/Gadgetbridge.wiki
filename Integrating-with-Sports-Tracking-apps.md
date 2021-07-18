Integrating Sports Tracking apps with Gadgetbridge Sports Activities/Workouts

Contents

[OpenTracks]()
[FitoTracks]()


If you like to make a GPS record of your activity, you can use another sports
tracking app and utilize some dedicated Gadgetbridge features that make
integration nicer.

### OpenTracks

### Settings

All these setting only need to be done once.

#### Enable heart rate data sharing in Gadgetbridge.

<img src=images/integrating_sports/01prefs.jpg height=200 alt="settings screenshot">
<img src=images/integrating_sports/02.jpg height=200 alt="settings screenshot">

#### Connect your watch/band to OpenTracks.

<img src=images/integrating_sports/07menu.jpg height=200 alt="settings screenshot">
<img src=images/integrating_sports/08settings.jpg height=200 alt="settings screenshot">
<img src=images/integrating_sports/08bluetooth_annotated.jpg height=200 alt="settings screenshot">
<img src=images/integrating_sports/09.jpg height=200 alt="settings screenshot">

#### Set autoexport.

Set OpenTracks to automatically export recordings. This only need to be done once. Set the output format as GPX. Ideally, set the output folder to be the Gadgetbridge [files folder](https://codeberg.org/Freeyourgadget/Gadgetbridge/wiki/Data-Export-Import-Merging-Processing#export-import-folder).

_At them moment, on Android 11 and newer, OpenTracks cannot export directly into Gadgetbridge [files folder](Data-Export-Import-Merging-Processing#user-content-export-import-folder) due to the Scoped Storage permissions, but you can always manually copy the file there, see for example [here](https://codeberg.org/Freeyourgadget/Gadgetbridge/wiki/Data-Export-Import-Merging-Processing#accessing-the-export-import-folder) or you can send it via the Gadgetbridge's GPX Receiver, see below._

<img src=images/integrating_sports/08settings.jpg height=200 alt="settings screenshot">
<img src=images/integrating_sports/11annotated.jpg height=200 alt="settings screenshot">

### Recording activity

#### Start recording

##### start recording an Activity on the band/watch

<img src=images/integrating_sports/treadmill.jpg height=200 alt="settings screenshot">
<img src=images/integrating_sports/recording.jpg height=200 alt="settings screenshot">

##### start recording in the OpenTracks

<img src=images/integrating_sports/07start.jpg height=200 alt="settings screenshot">
<img src=images/integrating_sports/10hr.jpg height=200 alt="settings screenshot">

#### Stop recording

When you are finished, stop recording on the watch and in OpenTracks. Sync the Sports Activities with Gadgetbridge.

<img src=images/integrating_sports/01workouts.jpg height=200 alt="settings screenshot">
<img src=images/integrating_sports/syncing.jpg height=200 alt="settings screenshot">

### Link recorded GPX with the Gadgetbridge Sports Activity

Open recorded Sports Activity
<img src=images/integrating_sports/01workouts.jpg height=200 alt="settings screenshot">

Edit GPX track

<img src=images/integrating_sports/13editgps.jpg height=200 alt="settings screenshot">

Select the track

<img src=images/integrating_sports/13_select.jpg height=200 alt="settings screenshot">

Confirm

<img src=images/integrating_sports/16ok.jpg height=200 alt="settings screenshot">

GPS track is not added 
<img src=images/integrating_sports/17.jpg height=200 alt="settings screenshot">

