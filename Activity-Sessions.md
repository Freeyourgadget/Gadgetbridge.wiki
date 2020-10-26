## Activity Sessions

This screen allows observing and analyzing your movement/activity sessions throughout the day without having to turn on explicit Activity Tracking on the watch. 

Make sure to adjust your step length (Gadgetbridge `Settings → About you → Step length`), for the displayed distance to be more realistic.

This is an initial concept, which already works quite well:

- Activity session is detected by steps per minute or by activity intensity. Minumum steps per minute ([this is internally linked to minimum intensity](https://codeberg.org/Freeyourgadget/Gadgetbridge/src/branch/master/app/src/main/java/nodomain/freeyourgadget/gadgetbridge/activities/charts/StepAnalysis.java#L49)) required for an activity to be detected as activity session can be set in the settings
- Activity session must have a minumum duration (can be set in the settings)
- Activity sessions are split by a pause longer then a given interval (can be set in the settings)
- Activity session is marked as Running if steps/m > 120 (can be set in the settings)
- Activity session is [marked as Excercise](https://codeberg.org/Freeyourgadget/Gadgetbridge/src/branch/master/app/src/main/java/nodomain/freeyourgadget/gadgetbridge/activities/charts/StepAnalysis.java#L147) if it has less the 200 steps but has heartRateAverage > 90 && intensity > 15

<img src="images/activity_list/activity_list.png" alt="activity list" width="200">

## Icons meaning:

- <img src="images/activity_list/ic_steps.png" alt="icon steps" width="20"> Total Steps
- <img src="images/activity_list/ic_distance.png" alt="icon distance" width="20"> Total Distance (steps * Step length (in the settings))
- <img src="images/activity_list/ic_intensity.png" alt="icon intensity" width="20"> Total Activity Intensity
- <img src="images/activity_list/ic_heartrate.png" alt="icon heart rate" width="20"> Average Heart rate


## Preference settings:

<img src="images/activity_list/activity_list_preferences.png" alt="activity list preferences" width="200">


### Further possible improvements:

- detect activities by ActivityKind (if stored in db)
- better detection of activity sessions - right now, there is one generic threshold. Maybe we could try to detect more "levels of activity" and split activities by these levels.
- add nicer names to some activity sessions (e.g. Morning walk)
- ... :)

