---
gitea: none
include_toc: true
---

Stub, needs extending.
# OpenTracks API

## Introduction

Device developers can use the new interface to add off-device GPS tracking (in OT) to a device. We have implementation in Fossil for workout app and for mibands/amazfits as a remote trigger via button actions where at this point, you can only start activity recording, stop will need to be enabled in OT... https://github.com/OpenTracksApp/OpenTracks/issues/1103, plus we have an extra access via Debug functions.

## API Implementation in Gadgetbridge

https://codeberg.org/Freeyourgadget/Gadgetbridge/src/branch/master/app/src/main/java/nodomain/freeyourgadget/gadgetbridge/externalevents/OpenTracksController.java


## A short explanation of how this integration with OpenTracks works:


Starting the recording from a device requires calling `startRecording()`
on this class. For a simple example, check out the implementation in
`WorkoutRequestHandler`, used by the Fossil HR series.
The OpenTracks class can be set in the Gadgetbridge settings and depends
on the installation source used for OpenTracks. Details can be found in
their documentation here: https://github.com/OpenTracksApp/OpenTracks#api
`startRecording()` sends an explicit Intent to OpenTracks signalling it
to start recording. It passes along the package name and class name of
our `OpenTracksController` which OpenTracks will use to send the 
statistics URIs to. After starting the recording service, OpenTracks
uses a new explicit Intent to start our `OpenTracksController` and passes
along the URIs and the read permissions for those URIs (using
`Intent.FLAG_GRANT_READ_URI_PERMISSION`). So at that point
`OpenTracksController` is started as a new `Activity` (or `Context`)
which has the read permissions for the statistics URIs. The controller
saves its `Context` into the `OpenTracksContentObserver` in the GB main
process, so it can keep running and read the statistics with the correct
`Context`. So, whatever class, device or activity calls the methods on
the `OpenTracksContentObserver` from, it will always work.

## What does it do for the user:

This can remotely start (and i the future also stop) OpenTracks fitness activity recording. OpenTracks can provide feedback about current status (duration of activity, speed and so on) of the activity. This is very simiar to the "Workout recording" in MiFit does (with the selection of type of workout and so on...).


## To use/test this practically, you can/need:

- download OpenTracks with this API
- enable the API on OpenTracks
- get debug or nightly of Gadgetbridge
- set "OpenTracks package name" in settings, based on which OpenTracks you installed
- Try the function either in:
    1. Fossil: it is implemented as a workout app
    2. Debug menu - you can use the "Fitness app tracking start" and "Show Fitness App Tracking status"
    3. In Mibands/Amazfit devices which support Button actions, you can choose the "Fitness app tracking start" as one of the actions

Reminder: you can only use the "Start recording" for now. If you want to test also the "Stop recording", you need to modify manifest file for OpenTracks and remove the comments from the commented out `android:name=".publicapi.StopRecording"` activity section.