---
gitea: none
include_toc: true
---

# OpenTracks API

## Introduction

This is a programming interface based on Android Intents to communicate with
OpenTracks - a fitness app.  OpenTracks can record GPS based activity/workout
and while doing that, provide live update of current status, for example speed,
duration of the activity and so on.

## For developers

Device developers can use this programming interface to utilize GPS tracking
for a smart band/watch device without GPS. We currently have implementation in
Fossil for it's workout app and for Mi bands/Amazfit bands/watches as a remote
trigger via Button actions. The Button actions allow you can to start activity
recording in OpenTracks by using the button on the smart band/watch. In the
Debug menu in Gadgetbridge, there are Start/Stop/Status buttons to do the same
without any involvement of a on wrist device.

## What does it do for the user:

This can remotely start (and i the future also stop) OpenTracks fitness
activity recording. OpenTracks can provide feedback about current status
(duration of activity, speed and so on) of the activity. This is very similar
to the "Workout recording" in MiFit does (with the selection of type of workout
and so on...). See short step by step manual below for how to use this.

## Current limitations

- At this point, recording can only be started. To stop the recording, you must
  open OpenTracks on the phone and long press the stop button. If you want to
  test the "Stop recording" via the API, you need to modify manifest file for
  OpenTracks and remove the comments from the commented out
  `android:name=".publicapi.StopRecording"` activity section, then compile it
  and use this self compiled version.

- The activity type (walking, running, biking...) is set in OpenTracks
  settings. So you cannot start activity recording and define the type of
  activity being recorded, but activity type can of course be changed via
  editing the recorded activity in OpenTracks later.

## To use this practically:

- download OpenTracks with this API implementation
- enable the API in OpenTracks
- self compile debug version of Gadgetbridge or use the [Nightly
  release](https://freeyourgadget.codeberg.page/fdroid/repo/)
- in Gadgetbridge settings, set "OpenTracks package name" based on which
  OpenTracks version you installed. (official, playstore, debug, nightly...)
- then you can try this function either in:
    - Fossil: 
        - it is implemented as a workout app
    - Gadgetbridge Debug menu:
        - use the "Fitness app tracking start" and "Show Fitness App Tracking
          status"
    - In Mibands/Amazfit devices which support Button actions:
        - set "Fitness app tracking start" as one of the Button actions

## API Implementation in Gadgetbridge

https://codeberg.org/Freeyourgadget/Gadgetbridge/src/branch/master/app/src/main/java/nodomain/freeyourgadget/gadgetbridge/externalevents/OpenTracksController.java

## A short explanation of how this integration with OpenTracks works:

Starting the recording from a device requires calling `startRecording()` on
this class. For a simple example, check out the implementation in
`WorkoutRequestHandler`, used by the Fossil HR series.  The OpenTracks class
can be set in the Gadgetbridge settings and depends on the installation source
used for OpenTracks. Details can be found in their documentation here:
https://github.com/OpenTracksApp/OpenTracks#api `startRecording()` sends an
explicit Intent to OpenTracks signalling it to start recording. It passes along
the package name and class name of our `OpenTracksController` which OpenTracks
will use to send the statistics URIs to. After starting the recording service,
OpenTracks uses a new explicit Intent to start our `OpenTracksController` and
passes along the URIs and the read permissions for those URIs (using
`Intent.FLAG_GRANT_READ_URI_PERMISSION`). So at that point
`OpenTracksController` is started as a new `Activity` (or `Context`) which has
the read permissions for the statistics URIs. The controller saves its
`Context` into the `OpenTracksContentObserver` in the GB main process, so it
can keep running and read the statistics with the correct `Context`. So,
whatever class, device or activity calls the methods on the
`OpenTracksContentObserver` from, it will always work.
