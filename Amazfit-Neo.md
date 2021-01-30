The Amazfit Neo has a simple monochrome LCD and an advertised battery life of ~28 days, which makes it much more like a regular watch than a smartwatch. Nonetheless it has sleep tracking and a heart rate sensor. Unlike some other Amazfit watches it uses a beeper instead of a vibrator.

To pair the watch with Gadgetbridge for the first time, you will need to use the official app and get the authentication key as described in [[Huami Server Pairing]].

### Current status

Most features were added in #2117 but a few features are not supported yet.

Works:
- find phone / watch
- set alarm
- live heart rate
- set time format
- most "display items" are displayed
- download/sync activity data
- setting automatic heart rate measurement interval
- synchronizing time

Feedback needed:
- inactivity notification
- workout screen
- "PAI"
- notifications
- disconnect notification

Does not work:
- weather
- enabling/disabling beeps (it keeps what is set in the proprietary app)
- a few display items are not shown (see below)
- cycling through the display items loops only in one direction

### Display items / pages

The watch allows you to cycle through the "display items" or pages using the "up" and "down" buttons.

Currently, 7 out of the 11 pages are shown on the watch:
- PAI
- DND
- heart rate
- weather
- stopwatch
- alarm
- world clock

The 4 missing pages:
- step count
- "distance"
- "consumption" (calories burned)
- battery level

Presumably because of the missing pages, cycling through them becomes strange, going "up" on the world clock page has no effect. It is still possible to reach the other 7 pages, only looping around by going "up" from the world clock page is broken.


### To Do

- figure out which `menuitem`s need to be added (and where) to reach the 3 missing pages
- make weather synchronization work
- figure out how to enable / disable beeps
- make an icon (using the Amazfit Bip icon currently)
- testing / feedback

### Feedback

There are still questions about whether some of the features work properly or not. Please give feedback (edit this page, open an issue, etc.), especially if you have used the proprietary app and know how it's supposed to work.

