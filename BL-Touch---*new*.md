## What is a BLTouch?
If you are here, you probably already know what a BLTouch bed level sensor is, but if not there are lots of videos on YouTube that can explain it. [Here's one.](https://www.youtube.com/watch?v=eF060dBEnfs) Luxuri firmware offers precompiled firmware builds that support the BLTouch bed sensor. This page explains how to install a BLTouch on a Tenlog D3-style printer, and covers some basic usage.

## Installing a BLTouch
These instructions are intended for beginners. There are other more elegant ways to install a BLTouch, but these instructions intend to keep the procedure as simple as possible.  
### Confirm Firmware Compatibility
The first thing to do is confirm that there is a version of the Luxuri firmware that supports your hardware configuration. You don't have to install it yet, but if you can't find firmware that supports it, installing a BLTouch will be a waste of time and money.
### Parts
Before attempting to install a BLTouch, you should collect the following parts:
- [A BLTouch sensor](https://www.antclabs.com/) - Many people believe the original made by ANTCLABS is superior to the cheaper copies.
- [An extension cable](https://www.amazon.com/BLTouch-Servo-Extension-Cable-SM-DU-1000/dp/B07R112MLD/ref=sr_1_2)
- Electrical tape
- Hardware to mount the sensor to the E1 extruder - here are some printable ones for common extruders
  - [Tenlog BMG (2021)](https://cults3d.com/en/3d-model/tool/bltouch-bracket-mount-for-tenlog-tl-d3-pro)
  - [Hictop Titan](https://github.com/klack/marlin/blob/master/docs/Titan-BL_Touch-Mount.stl)
  - [Tenlog Original](https://www.thingiverse.com/thing:4726829)

### Instructions
1. Using the mounting hardware you printed earlier, attach the BLTouch to your E1 (left hand) extruder. Ensure that the tip of the sensor pin, when retracted, is 2.3 to 4.3mm above the tip of the nozzle as in the diagram below.  
![BLTouch Dimensions](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/bltouch/BLTouch_Dimensions.jpg)  
**BLTouch Dimensions**

1. Connect the extension cable to the sensor, and loop the extension cable over the top of the printer frame the same as the extruder cable. Make sure the extension cable won't bind during operation so it does not pull on the sensor or it may unplug itself, or possibly affect sensor measurements. It might be a good idea to attach the BLTouch cable to the extruder cable with a zip tie to eliminate strain at the connector.

1. 