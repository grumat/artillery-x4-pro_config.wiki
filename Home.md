Welcome to the GruMat's Artillery X4 Pro Config wiki!


This repository stores my tinkering findings on the Artillery Sidewinder X4 Pro, a 3D printer I own.

While Artillery produces very robust 3D printers, software support is very limited and good quality results requires a lot of experiencing. I replaced an "Ender" printer by this one, since the delivered mechanical parts are far superior for the same price tag when comparing to my initial printer.

The first impact I noticed, while the Ender "just" started to print without any initial tuning, the Artillery requires you a complete *Z-Offset ritual* before trying some prints.

Although not so complicated, manual adjustments require you to gain *mechanical feeling*, which comes with quite some try, fail and retry cycles.


# My Setup

The information provided here is based on the following versions:
- OrcaSlicer 2.3.1
- Artillery SW4-Pro firmware 1.5.3


## Orca Slicer

I switched all my experience to OrcaSlicer and I am not willing to try anything developed by hardware manufacturers. This is the same if you buy a Toyota with a Toyota navigation system. Although you can use it for street guidance it is never comparable to Google Maps, Microsoft Here We Go or Waze. And it just never will be. 


## Artillery SW4-Pro firmware 1.5.3

There are lots of reports on the Internet regarding failures happening with these machines when using older firmware versions. Specially the hot end crashing into the build platform. From day 1, I upgrade my firmware to avoid any inconvenience and I recommend to the exactly the same, if you own this printer.


# Tips And Infos

Below follows a collection of articles organized by general use cases.

## Access Printer using a PC

These are articles showing ways to access and configure your printer using a PC:
- [Fluidd Access](Fluidd-Access) covers some of the features offered by the Web interface of the printer.
- [SSH Access](SSH-Access) describes how to access the Artillery SSH console.
- [Advanced SSH Access](Advanced-SSH-Access) covers the use of SSH keys to have direct `root` user access. It also covers the use of WinSCP.
- [Terminal Access Using COM Port](Terminal-Access-Using-COM-Port) is similar to the previous article, but uses a USB-C cable to access the Linux system.

## Printer Configuration

These articles show how to update specific printer settings:
- [Interactive Z‐Offset Calibration Guide](Interactive-Z‐Offset-Calibration-Guide) shows a method better than the touch panel to calibrate Z-Offset.
- [Adjusting Bed Level Screws](Adjusting-Bed-Level-Screws) shows how to use the `SCREWS_TILT_CALCULATE` Klipper command with the Artillery SW-X4 Pro.
- [Improved Beb Mesh Calibration](Improved-Beb-Mesh-Calibration): Shows how to configure Klipper to sample more points of your print bed to improve bed levelling issues.
- [Fan Noise Reduction](Fan-Noise-Reduction) describes a couple of tips to reduce noise caused by fans.
- [Smarter Mainboard Fan Controller](Smarter-Mainboard-Fan-Controller) shows a way to reliably use the main-board controller fan, based on multiple sensors.
- [Temperatures for Host and MCU](Temperatures-for-Host-and-MCU) describes how to add temperatures to the monitoring panel of your web interface.
- [PID Calibration](PID-Calibration): An article showing how to improve nozzle temperature regulation.
- [Belt Tension Calibration](Belt-Tension-Calibration): This article discusses the basics for belt tension calibration.

## Printer MODs

In this section you will find some suggested printer modifications:
- [Fan Duct to Improve Stepper Drivers Cooling](Fan-Duct-to-Improve-Stepper-Drivers-Cooling): describes a simple modification that improves stepper drivers cooling.
- [Adding an Additional USB Connection](Adding-an-Additional-USB-Connection): describes the steps on how to add an additional USB 2.0 connector to your printer.
- [Noise Reduction Modifications](Noise-Reduction-Modifications): is an article that describes how to use noise dampening elements to reduce noise levels up to 10dBA.
- Replacing Inductive Sensor by industrial grade precision **Panasonic-GX‐H12A**: Please see the article collection about Z-Offset in the **Issues and Fixes** section below

## Printer OS Updates and Low-Level Configuration

These articles show how to update printer OS and services:
- [Writing an eMMC Image](Writing-eMMC-Firmware) describes how to write an image file to unbrick your printer, if needed.
- [Migrating to a 32GB eMMC](Migrating-to-a-32GB-eMMC) shows you how to copy your original firmware to a new 32GB card.
- [Updating Linux Installation of Your Printer](Updating-Linux-Installation-of-Your-Printer) shows how to use SSH access to update Linux files and provide security updates to your device.
- [Klipper Update](Klipper-Update): This article is based on the **Savvas Efstratiadis** Klipper update guide, but also shows how to update Klipper on the MCU.


## More Information

These are articles with general information:
- [Under the Cover](Under-the-Cover) shows a collection of photos of the printer internal circuits.
- [Mainboard MCU Pinout](Mainboard-MCU-Pinout) documents the mainboard pinout.
- [STM32 MCU Firmware Backup Using the SSH Terminal](STM32-MCU-Firmware-Backup-Using-the-SSH-Terminal) walks through the step of DFU access of the STM32 MCU.
- [Filament Tips](Filament-Tips) contains a short annotation of filament calibration information and should be used as a start point for Filament usage.


# OrcaSlicer Configuration

This section contains some tips for OrcaSlicer:

- [Nozzle Wipe and Purge Line Fix](Nozzle-Wipe-and-Purge-Line-Fix) fixes the issue of cold hot-end during print start. This affects users of OrcaSlicer.

- [Redesign of Orca Startup Code](Redesign-of-Orca-Startup-Code) describes my complete redesign of Orca Startup Code SW4 Printers.


# Issues and Fixes

This section collects my improvements to the original printer configuration.

- [Automatic Unbrick Tool](Automatic-Unbrick-Tool) describes an automatic printer unbrick tool developed by myself.
- [X Homing For Pause](X-Homing-For-Pause): Have you reached the end of a filament spool and print head stays straight over your model? Purging new plastic spool messes the current print object... Here is the solution!
- [Z-Offset - Master Roadmap](Z‐Offset-‐-Master-Roadmap) Achieving Sub-Micron Precision on the Artillery SideWinder X4
    - [The Inductive Z‐Probe](The-Inductive-Z‐Probe): Improve your Z offset
    - [Tweak 5: Installing Filter Capacitors](Tweak-5-‐-Installing-Filter-Capacitors)
    - [Continuation: The Professional Upgrade (Panasonic-GX-H12A)](Continuation-‐-The-Professional-Upgrade-(Panasonic-GX‐H12A)): Moving beyond the limits of generic sensors to industrial-grade precision.
- [Unbrick Printer Having SSH Access](Unbrick-Printer-Having-SSH-access): Uses a clone version of Artillery installation in and USB Flash to recover the printer without opening the printer


