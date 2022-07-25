
## What is Luxuri Firmware? 
Luxuri Firmware brings TJC screen compatibility for **Marlin 2**.  It works on printers such as the **Tenlog D3**.  The screen acts as a host (similar to octoprint).  Only minimal changes are made to Marlin 2 to accommodate this.

It is comprised of:
* Lux Framework - A Model View Controller Framework for Nextion and TJC devices
* Luxuri - A printer application built on top of the Lux Framework
* The accompanying Marlin 2 firmware for Tenlog machines

Project Status: **Alpha 5 Testing**

**Not Supported**: DWIN Screen (Green board in color)

## Installation
**WARNING:** Turn the power off before unplugging extruder cables.

To install Luxuri firmware, we need to flash both the printer and screen separately.  Most bed size, driver type, and extruder combinations are pre-compiled.  Choose your firmware file based on your machine's configuration, using the following abbreviations:

For example: If you have a Tenlog D3P with 2208 Drivers, an optical Y endstop, and stock extruders you would choose: `D3P_2208_OpticalY.hex`
```
Abbreviations:
Printer Models:
  Tenlog D3P, Hictop D3 Hero, Copymaster = D3P
  Tenlog D3S = D3S
Stepper Drivers:
  Allegro A4988 = A4988
  TMC 2208 = 2208
  TMC 2209 = 2209
  TMC 2209 for BTT SKR Pro, Octopus = Driver2209BTTSKRPRO
Y Endstop Type (Default is manual switch):
  Optical Y = OpticalY
Probes:
  Antclabs BL-Touch = BLTouch
Extruders (Default is stock extruder):
  Hictop Titan Extruder = Titan
  Biqu H2 = H2
Acessories:
  AC Mains Heat Bed = ACBed
  Big Tree Tech Smart Filamant Sensor = BTTSFR
Alternate Boards:
  Big Tree Tech SKR Pro = BTTSKRPRO
  Big Tree Tech Octopus = OCTOPUS

If you find there is a combination missing, let us know and we will add a build for it.
```
1.  Download the Marlin 2 binary for your printer configuration (or compile from source).

2.  Download the Touchscreen binary.

3.  Verify you have an known existing configuration of all components, including motherboard, endstops, extruders, power supply, power relay board, and touch screen.  Take pictures of the insides of your machine and submit them to #machine-pics in the Discord channel if you are unsure.

4.  Install the touchscreen firmware by removing the bottom of the machine and inserting a micro sd card containing only the touchscreen firmware.  **WARNING: Be careful when removing the bottom cover**, the cooling fan wires are attached to it.  Power off and then power on the machine to flash the firmware.  Remove the sdcard when finished.  

5.  Install the Marlin 2 firmware over USB (115200 baud).

6.  Navigate to the settings page on the touch screen and press `Reset`.  **WARNING: Use 0 as a value for Z2 offset.  Do not use any previous values.**

7.  Press `PID Tune` from the Settings menu on the touch screen.  

8. Print out the touch screen frame so you can easily access the sdcard slot in the future, or use an sdcard extender secured with hot glue.

## Download Files
https://drive.google.com/drive/folders/1J29EC69lx0prYdS_4dROuABKShP1F3vV

## Other Info

**The Ideal Machine**

This machine configuration gives the greatest features.  You should build it!

- Tenlog TL-D3 or equivalent Hictop, Copymaster 
- TJC 4.3” touch screen
- TMC 2209 drivers
- BL-Touch probe
- Magnetic bed
- PEI steel spring sheet
- AC mains bed heater
- SSR relay
- Wire inspection and grounding

**Buy a TJC screen**
https://www.aliexpress.com/item/1005001356272544.html
https://www.aliexpress.com/item/1005002506549599.html (Capactive)

**Report Issues Here**
https://github.com/klack/marlin/issues

**Vote and Create Feature Requests Here**
https://www.reddit.com/r/LuxuriFeatures/

## Obligatory stuff
THIS WILL VOID YOUR MANUFACTURER WARRANTY

Do not run this firmware on production machines.

This firmware is a community effort and is not affiliated with Tenlog, Hictop, Copymaster, Nextion, TJC or other distributers.

You assume all risk and liability by installing this firmware.
It is standard practice for a manufacturer to void your warranty for installing a custom firmware.