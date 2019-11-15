## Configurable button events

Some devices offer a button press to be recognized in the Gadgetbridge and allow assigning actions to these presses.
Currently, this is available in MiBand 2 and Amazfit Bip. (know about mode? Please help with edits).

### Gadgetbridge configuration:

* In `Device specific settings` go to `Button actions`.
* Set Enable button action to ✔️
* Button press count - set to your desired number of consequent presses.

### Easer

To make use of these, you need to now catch the sent broadcast message and trigger an action. You need an app to do this, you can install [Easer](https://search.f-droid.org/?q=easer)

### Easer configuration

This example shows how to make play/pause toggle:

* Allow permissions
* Create configuration via Menu → Data
* Profile → + → Title: Toggle → Select an Operation → Android → Media Control → Toggle Play/Pause
* Event → + → Title: Broadcast → Choose an Event → Android → Receive Broadcast → Action: `nodomain.freeyourgadget.gadgetbridge.mibandButtonPressed`
* Condition → Leave empty
* Script → + 
    * Profile: select Toggle
    * Event: select Broadcast

* _Profit ;)_
