## Configurable button events

Some devices offer a button press to be recognized in the Gadgetbridge and allow assigning actions to these presses.
Currently, this is available in MiBand 2, Amazfit Bip and Amazfit Bip Lite. (know about mode? Please help with edits).

You can configure Gadgetbridge to send a broadcast message with a variable `button_id`. This button id is indicating number of `sets` of consequent button presses.


### Gadgetbridge configuration:

* In `Device specific settings` go to `Button actions`.
* Set Button actions to Enabled
* Button press count - set to your desired number of consequent presses to form a `set`, for example **1**
* Maximum delay between presses - time (ms) within which button presses are joined together into `sets`, for example **500**
* Delay after button action - time (ms) within which `sets` are joined together, for example **2000**

Now, if you press **1x**, this will result in emitting an Android  broadcast message: `nodomain.freeyourgadget.gadgetbridge.mibandButtonPressed` with a parameter `button_id` **1**.

If you press quickly **2x** (two sets of one), this will result in emitting an Android  broadcast message: `nodomain.freeyourgadget.gadgetbridge.mibandButtonPressed` with a parameter `button_id` **2**.

If you press quickly **3x** (three sets of one), this will result in emitting an Android  broadcast message: `nodomain.freeyourgadget.gadgetbridge.mibandButtonPressed` with a parameter `button_id` **3**. You must manage to make these three presses within the **2000** ms (2 seconds).

For demonstration, not that it would be too useful, you can change how many presses are needed for one set, for example set `Button press count` to **2** and `Delay after button action` to **3000** (it takes more time to perform these presses), and if you press quickly **6x** (three sets of two), this will result in emitting an Android  broadcast message: `nodomain.freeyourgadget.gadgetbridge.mibandButtonPressed` with a parameter `button_id` **3**. You must manage to make these six presses within the **3000** ms (3 seconds).



### Easer

To make use of these broadcast messages, you need to now catch the sent broadcast message and trigger an action. You need an app to do this, you can install [Easer](https://search.f-droid.org/?q=easer)

### Easer configuration

This example shows how to make play/pause toggle to the broadcast `nodomain.freeyourgadget.gadgetbridge.mibandButtonPressed` without utilizing the `button_id`:

* Allow permissions
* Create configuration via Menu → Data
* Profile → + → Title: Toggle → Select an Operation → Android → Media Control → Toggle Play/Pause
* Event → + → Title: Broadcast → Choose an Event → Android → Receive Broadcast → Action: `nodomain.freeyourgadget.gadgetbridge.mibandButtonPressed`
* Condition → Leave empty
* Script → + 
    * Profile: select Toggle
    * Event: select Broadcast

* _Profit ;)_

**Note:** "Toggle Play/Pause" via Easer will hang up a phone call.





