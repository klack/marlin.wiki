:flag_fr: Traduction française disponible ci-dessous

**What is Luxuri Firmware?**
It stands for: *Lux Universal RepRap Interface*

It is composed of:
* Lux Framework - A Model View Controller Framework for Nextion and TJC devices
* Luxuri - A printer application built on top of the Lux Framework
* And the accompanying Marlin 2 firmware for Tenlog machines

**Project Status**
Alpha 5 Testing:  Test Marlin 2.0.9+

**Instructions**
```
WARNING: Do not unplug Extruder cables with power on.
WARNING: Use 0 as a value for Z2 offset.  Do not use tenlog values.

Choosing a firmware file:
Choose your firmware file based on your machine's configuration, using the following abbreviations:
 
Abbreviations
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
  TH3D EZABL = EZABL
Extruders (Default is stock extruder):
  Hictop Titan Extruder = Titan
Acessories:
  Big Tree Tech Smart Filamant Sensor = BTTSFR
  AC Mains Heat Bed = ACBed
Alternate Boards:
  Big Tree Tech SKR Pro = BTTSKRPRO
  Big Tree Tech Octopus = OCTOPUS

For example: If you have a Tenlog D3P with 2209 Drivers, an optical Y endstop, and Hictop Titan Extruders you would choose:
   D3P_2209_OpticalY_Titan.hex
If you find there is a combination missing, let us know and we will add a build for it.

1.  Download the Marlin 2 binary for your printer configuration (or compile from source).

2.  Download the Touchscreen binary.

3.  Take pictures of the insides of your machine and submit them to #machine-pics. BE CAREFUL WHEN REMOVING THE BOTTOM COVER, the cooling fans are attached to it.

4.  Verify you have an known existing configuration of all components, including motherboard, endstops, extruders, power supply, power relay board, and touch screen.

5.  Install the touchscreen firmware by opening the bottom of the machine and inserting a micro sd card containing only the touchscreen firmware.  Remove the sdcard when finished.

6.  Install the Marlin 2 firmware over USB (115200 baud).

7.  Be ready on the power-switch until you can verify your motor directions are correct.

8.  Load factory defaults from the touch screen.  DO NOT SKIP!

9.  Run PID Autotune from the Settings menu on the touch screen.  DO NOT SKIP!

10. Print out the touch screen frame so you can easily access the sdcard slot in the future, or use an sdcard extender secured with hot glue.

```

**Study the G-Code**
 :point_right:  https://marlinfw.org/meta/gcode/

**The Ideal Machine**
This machine configuration gives the greatest features.  You should build it!

- Tenlog TL-D3 or equivalent Hictop, Copymaster 
- Nextion or TJC 4.3” touch screen
- TMC 2209 drivers
- BL-Touch probe
- Magnetic bed
- PEI steel spring sheet
- AC mains bed heater
- SSR relay
- Wire inspection and grounding

**Not Supported**
- DWIN Screen

**Marlin 2 binaries**
https://drive.google.com/drive/u/0/folders/13Ch4BCpeF02X2iagokpnte_QyEn5BtbY

**Touchscreen binary**
https://drive.google.com/drive/u/0/folders/1OtqDzn0OifB6CsLzjLCY8ndRhFTJ3ebj

**Purchase the TJC screen**
https://www.aliexpress.com/item/1005001356272544.html
https://www.aliexpress.com/item/1005002506549599.html (Capactive)

**Marlin 2 sources**
https://github.com/klack/marlin

**Report Issues Here**
https://github.com/klack/marlin/issues

**Vote and Create Feature Requests Here**
https://www.reddit.com/r/LuxuriFeatures/

**Obligatory stuff**
THIS WILL VOID YOUR MANUFACTURER WARRANTY
Do not run this firmware on production machines.

This firmware is a community effort and is not affiliated with Tenlog, Hictop, Copymaster, Nextion, TJC or other distributers.

You assume all risk and liability by installing this firmware.
It is standard practice for a manufacturer to void your warranty for installing a custom firmware.