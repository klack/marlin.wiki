Over the years, the Tenlog line of IDEX printers has shipped under several different brand names with an array of different hardware. You will have to identify the different parts to determine whether Luxuri firmware is compatible with your printer, and to choose the correct version of the firmware to install.

If you decide to flash Luxuri firmware onto your printer, you will need to remove the bottom cover to access the micro-SD card slot on the display so if you are trying to avoid removing the cover during the hardware identification phase, you should know you will probably have to open it up later anyway.

The builds are identified by a series of text flags that identify which hardware options they support. This page explains how to identify which flags you should use for your specific printer. The specific flags are listed on this page in ***ITALICS***.

## Identify Your Printer
Luxuri firmware was created specifically to support the following printers. If you don't have one of these, Luxuri probably will NOT work for you. If you do have one of these printers, you will need to identify the rest of the parts inside your printer. **Luxuri DOES NOT currently support the Tenlog D3 V2 with the new 32-bit mainboard.**

* Tenlog D3 Pro - ***D3P***
* Tenlog D3 - ***D3P***
* Hictop D3 Hero - ***D3P***
* Copymaster 300 V2 - ***D3P***
* Tenlog Hands 2 - ***D2P***
* Tenlog D5 - ***D5***
* Tenlog D6 - ***D6P***


## Identify Your Mainboard
Luxuri supports the older 8-bit mainboards sold by Tenlog and others, but does not currently support the new 32-bit mainboard of the new Tenlog D3 V2. Here are some things to look for to make sure your mainboard is compatible:

* If your printer uses a full-sized SD card, Luxuri should be compatible. The 32-bit mainboards use a microSD card also known as a TF card.
* If there is a version label on the board itself that is no greater than V2.X, Luxuri should be compatible. The first 32-bit board is V3.0.

![Example of a compatible mainboard version](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/ident_mainboard/MainboardV2.jpg)  
**Example of a compatible mainboard version**  

![The INCOMPATIBLE 32-bit V3.0 board](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/ident_mainboard/32-bitMainBoard.jpg)  
**The INCOMPATIBLE 32-bit V3.0 board**  


## Identify Your Display
Luxuri only supports TJC model displays made by Nextion. Look for the following to identify a compatible display board:

* The board itself is blue
* There is a model number printed on the display board that starts with the letters "TJC"

![Example of a TJC display](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/ident_display/TJC4827X343_011_P02.jpg)  
**Example of a TJC display**  

![A valid model number](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/ident_display/TjcModelNumber.jpg)  
**A valid model number**  


## Identify Your Stepper Drivers
To select the correct version of Luxuri, you need to determine which stepper drivers you have. Most Tenlog printers shipped with TMC2208 drivers, but if you are not sure, you can unplug a driver from the board to determine which type it is. The following should allow you to identify which 

### TMC 2208 - ***2208***
* By far the most common stepper shipped by Tenlog
* On the underside of the stepper driver (opposite the heat sink), there is a microchip that will have the number '2208' printed on it
* The linear advance feature does not work with the 2208 driver because of a bug in the driver hardware

### TMC 2209 - ***2209***
* You probably only have this driver if you bought your printer from an Amazon listing that specifically advertised '2209' drivers
* On the underside of the stepper driver (opposite the heat sink), there is a microchip that will have the number '2209' printed on it
* If you have TMC2209 drivers and install the TMC2208 firmware, the printer should work, but all of your stepper motors will turn in reverse, and the linear advance feature will not be enabled

### Allegro A4988 - ***A4988***
* You may have these drivers if your printer was made before 2022
* On the underside of the stepper driver (opposite the heat sink), there is no microchip with writing on it - the 4988 chip is on the top of the board under the heat sink where you cannot see it

![The underside of a TMC2209](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/ident_steppers/TMC2209.jpg)  
**The underside of a TMC2209**  

![The underside of an Allegro A4988](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/ident_steppers/A4988.jpg)  
**The underside of an Allegro A4988**  


## Identify Your Extruders
There have been several different extruders offered for the D3 printer line, but to install Luxuri firmware, you only need to determine whether you have one of the extruders listed below. If not, you don't need a build flag to represent your extruders.

### How to identify Titan extruders - ***Titan***:
* They DO NOT have "E1" or "E2" or any other text printed on the cover
* The filament release lever sticks straight up out of the top of the extruder
* If you install firmware for Titan extruders, but you do not have Titan extruders, your right-hand (E2) extruder will probably turn backwards
* They look like the following pictures:

![Titan extruder front view](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/ident_extruders/HictopTitanExtruderFront.jpg)  
**Titan extruder front view**  

![Titan extruder side views](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/ident_extruders/HictopTitanExtruderSides.jpg)  
**Titan extruder side views**  


## Identify Your Endstop Sensors
Some of the Tenlog printers use mechanical switches for endstops, while others use optical sensors. You'll need to identify which type you have by finding the Y-axis endstop. Look at the rear of the top surface of the printer's base - under the bed at the back of the printer.

### Mechanical Sensor
* Has a small metal lever that pushes a button and makes an audible click

### Optical Sensor - ***OpticalY***
* Shines a red light while the printer is on
* Never makes physical contact with anything

![Optical Y Endstop](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/ident_endstops/OpticalEndstop.jpg)  
**Optical Y Endstop**  

![Example Mechanical Endstop Switch](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/ident_endstops/MechanicalEndstop.jpg)  
**Example Mechanical Endstop Switch**  


## Do You Have A BLTouch Bed-Leveling Sensor
None of the Tenlog printers come with a bed sensor so if you have one, you probably installed it yourself. If you want to install one, here are some instructions. The build flag is ***BLTouch***.


## Do You Have An AC Bed Heater
If you don't know if you have an AC bed heater, you almost certainly don't have one. It is a pretty ambitious upgrade that you probably would have done yourself. If you have one, look for build flag ***ACBed***.

[How to install an AC Bed Heater](https://www.youtube.com/watch?v=1VyFejiKkSQ)

