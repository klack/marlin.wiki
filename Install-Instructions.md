## INSTALLING THIS FIRMWARE WILL VOID YOUR MANUFACTURER'S WARRANTY

**This firmware is a community effort and is not affiliated with Tenlog, Hictop, Copymaster, LNL, Nextion, TJC or other distributers.  You assume all risk and liability by installing this firmware. It is standard practice for a manufacturer to void your warranty for installing a custom firmware.**

## THIS FIRMWARE DOES NOT CURRENTLY SUPPORT THE 32-BIT MAINBOARD ON THE TL-D3 V2

***

## Installation
**WARNING:** Turn the power off before unplugging extruder cables.

To install Luxuri firmware, we need to flash both the mainboard and display separately.  Firmware is precompiled for most common hardware combinations.  Choose your firmware file based on your machine's hardware configuration using the flags listed below. If you need help determining your hardware configuration, find it [here.](https://github.com/klack/marlin/wiki/Hardware-Identification)

***Example: If you have a Tenlog D3 Pro with 2208 Drivers, an optical Y endstop, and stock extruders you would choose: `D3P_2208_OpticalY`***  

***Build Flag Reference:***
```
Printer Models:
  Tenlog D3 Pro, Hictop D3 Hero, Copymaster = D3P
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
Extruders (Default is all OEM extruders except Titan):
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

## Install Instructions
Verify you have a compatible hardware configuration. [This page can help you identify your hardware.](https://github.com/klack/marlin/wiki/Hardware-Identification) Take pictures of the insides of your machine and submit them to #machine-pics in the Discord channel if you are unsure.

### Install Display Firmware
If you have a TJC Display, use the following instructions to install Luxuri firmware. If you have a DWIN screen, this install is outside the scope of these instructions, you can find more information on [this page.](https://github.com/klack/marlin/wiki/DWIN-Display-Notes)

1. Download the touchscreen firmware binary from [this repository](https://drive.google.com/drive/folders/1EkIQ-dr1vHxTa2snIMHxBTEO7lHJacrt). Look for a .tft file in the 'TJC Touch Screen' folder.

1. Power off the printer.

1. Open the bottom cover of the printer to access the microSD card reader on the TJC display board. ***WARNING: When removing the bottom cover, be careful of the fan wires.***

1. Insert the microSD card into the reader on the TJC display and power on the printer, then wait for the screen to finish flashing.

1. Remove the microSD card.

1. Proceed to install mainboard firmware.

### Install Mainboard Firmware ###
There are several ways to load the firmware onto the mainboard. These instructions are only going to discuss using PrusaSlicer, but it is possible to use Cura or xloader or numerous other programs.

1. [Download the Luxuri firmware binary for your printer configuration](https://drive.google.com/drive/folders/1EkIQ-dr1vHxTa2snIMHxBTEO7lHJacrt) (or compile from [source](https://github.com/klack/marlin)). The binary file will be a `firmware.hex` file or possibly `firmware.bin`.

1. If you do not have PrusaSlicer installed on a computer, [install that next](https://www.prusa3d.com/page/prusaslicer_424/).

1. Run PrusaSlicer. If the Configuration Wizard window pops up, you can click `Cancel` to skip this step.  
![Prusa Configuration Wizard](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/install_instructions/PrusaSlicerConfigWizard.jpg)

1. In PrusaSlicer, navigate to **Configuration -> Flash Printer Firmware**

1. In the window that appears, select the firmware binary file you downloaded, and select the COM port that represents your printer. It may look like the example below.  
![Prusa Configuration Wizard](https://github.com/klack/marlin/blob/lux-marlin-2.0.9.2/docs/install_instructions/PrusaFirmwareFlasherScreen.jpg)

1. Click the `Flash!` button to start installing firmware.

1. Wait for the flash procedure to finish.

1. Proceed to post-install configuration.

### Post Install Configuration ###
Before using your new firmware, there are some configuration tasks that must be completed.

1. ***Reset Settings*** - On the TJC display, navigate to Settings and press `Reset` - This will reformat the EEPROM storage to be compatible with the new firmware.

1. ***PID Autotune*** - On the TJC display, navigate to Settings -> PID Tune, and run the automated procedure - This sets the parameters that allow the heating algorithm to maintain a consistent temperature.

## Download Links
[Compiled binaries](https://drive.google.com/drive/folders/1EkIQ-dr1vHxTa2snIMHxBTEO7lHJacrt)  
[Source code](https://github.com/klack/marlin)

