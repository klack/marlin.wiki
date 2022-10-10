## What is Luxuri Firmware? 
Luxuri Firmware provides open source Marlin 2 firmware that is compatible with certain printers made by Tenlog, Hictop, or Copymaster that use a TJC display made by Nextion. In particular, this firmware supports Tenlog D3 models that use an 8-bit main board.

###Luxuri firmware is comprised of:
* Lux Framework - A Model View Controller Framework for Nextion and TJC devices
* Luxuri - A printer application built on top of the Lux Framework
* The accompanying Marlin 2 firmware for Tenlog machines


## Should I Install Luxuri Firmware?
**If any of the following is true, you should probably NOT install Luxuri firmware:**
* You have a Tenlog D3 **V2** and/or you have upgraded your main board to the new 32-bit version - v3.0 - Luxuri does not currently support this board
* You are happy with the OEM firmware, and it has all the features you need
* You do NOT have a Nextion TJC display in your printer (Luxuri is NOT compatible with DWIN displays)
* You want to maintain the warranty on your printer, and/or you expect the factory support team to honor your requests

If you are comfortable working on your own hardware and you aren't worried about your warranty, then the main reason to install Luxuri is that you want features not available in the proprietary OEM firmware. Luxuri firmware supports BLTouch and linear advance features, and precompiled builds are provided for most common hardware configurations. If you want other configurations that aren't precompiled, you can always download the code and compile it yourself.


## Is My Printer Compatible With Luxuri?
Over the years, the Tenlog line of IDEX printers has shipped under several different brand names with an array of different hardware. You will have to identify the different parts to determine whether Luxuri firmware is compatible with your printer, and to choose the correct version of the firmware to install.

* [Identify Your Printer](https://github.com/klack/marlin/wiki/Hardware-Identification#identify-your-printer)
* [Identify Your Mainboard](https://github.com/klack/marlin/wiki/Hardware-Identification#identify-your-mainboard)
* [Identify Your Display](https://github.com/klack/marlin/wiki/Hardware-Identification#identify-your-display)
* [Identify Your Stepper Drivers](https://github.com/klack/marlin/wiki/Hardware-Identification#identify-your-stepper-drivers)
* [Identify Your Extruders](https://github.com/klack/marlin/wiki/Hardware-Identification#identify-your-extruders)
* [Identify Your Endstop Sensors](https://github.com/klack/marlin/wiki/Hardware-Identification#identify-your-endstop-sensors)
* [Have You Installed a BLTouch?](https://github.com/klack/marlin/wiki/Hardware-Identification#do-you-have-a-bltouch-bed-leveling-sensor)
* [Do You Have An AC Bed?](https://github.com/klack/marlin/wiki/Hardware-Identification#do-you-have-an-ac-bed-heater)


If your printer is compatible, you can proceed to [Installation](https://github.com/klack/marlin/wiki/Installation)