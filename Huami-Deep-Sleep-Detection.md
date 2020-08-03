### No Deep Sleep detection on Huami devices

It is present in ALL Huami devices, with the exception of VERY EARLY factory version of the Amazfit Bip and older Mi Band 2 firmwares.

The reason is that the devices no longer properly distinguish between light and deep sleep but set some *flags* or *hints* for later analysis which is probably done in Mi Fit.

We ignore those information completely because despite of some theories and discussion, it is still unclear how all this works. This information still lands in the database, so if we fix analysis it will retroactively work.

Having said that, the `Use heart rate sensor to improve sleep detection" works and you get good view into your HR during sleep:


<img src="sleep_01.png" alt="Sleep example 1" width="200"/>
<img src="sleep_02.jpg" alt="Sleep example 2" width="200"/>
