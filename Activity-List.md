## Activity list

It detects active parts of the day and lists them, without the need to turn on activity tracking on the watch. This is an initial concept, which already works quite well:

- an activity is detected by steps per minute, to stay device agnostic
- activities are split by a pause longer then specified interval
- only active steps are used (>80)
- running is detected as well (steps/m > 120)
- all above mentioned values are available via menu settings

<img src="images/activity_list/activity_list.png" alt="activity list" width="200">

### Further possible improvements:

- detect activities by ActivityKind (if stored in db)
- better detection of activities splits
- add nicer names to some activities (e.g. Morning walk)
- ... :)

## Preference settings:

<img src="images/activity_list/activity_list_preferences.png" alt="activity list preferences" width="200">

