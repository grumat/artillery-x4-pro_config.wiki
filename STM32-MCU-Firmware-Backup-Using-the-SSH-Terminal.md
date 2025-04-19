This article play a bit with low level commands to perform a STM32 firmware backup. Hopefully, this serves as inspiration for those wanting to upgrade Klipper.

> Your printer **already has the Klipper.bin** on the `/home/mks/Klipper.bin` file.
This article show how to produce another copy and intends to be an exercise for users that wants to upgrade Klipper. I will not show how to do this, because this information is free to be used and I will not warrant if something goes wrong and you brick your printer trying to write your own `Klipper.bin` firmware.  
But yes, with a couple of modification, easily found on the web, you are able to write your own firmware into the MCU and avoid the endless recovery loop of your UI trying to fix your printer.

# Introduction

A printer supporting Klipper is divided in two processing units:
- The main unit which is a RockChip RK3328 64 bits CPU, running a Linux distribution, which has enough power to run Klipper and the web services required for the high level access to your printer
- The hardware control unit, which is a STM32F402 32 bits MCU, running the Klipper firmware. This unit has direct access to the hardware and can control hardware signals in realtime, using dedicated high precision timers.

## Dual Processor Approach

Differently from Marlin which uses a single MCU to control the entire printer, Klipper is divided in two distinct parts: A collection of Python scripts to be executed on the 64-bit CPU and a C source code to be compiled and installed on the control MCU.

This might be an overkill, but the idea behind Klipper is simple: Use Python, which has a comprehensive library, although one of the slowest programming languages today and a highly optimized C code on the hardware control side.

The MCU is well tuned for a realtime application and the CPU is tuned for features, management and flexibility.

## Main Processor: Python Language

As I told before, Python is one of the slowest programming languages today, but it is very flexible and has a powerful and comprehensive library. Support for web services, high precision math, database and other advanced features is therefore available.  
It is also an interpreted language, which means you can almost make changes on the fly to your code and development may improve this way. Also it has a large community.

## Hardware Control Processor: C Language

But for time critical tasks C is almost unbeatable, so the motion system requires a control with high speed and precision. A very lean C program that knows how to control motors, lights, thermometers and high power switches is installed on a MCU that doesn't have a operating system sharing hardware resources. So it is dedicated to promptly execute commands sent by the Python code.  
Because this core has a lean interface, it does not change so much. In the upgrade path, it is usually not needed to have an update when minor changes and bug fixes are added to Klipper.

## Using the Klipper Source files

Because python is an interpreted language it is not necessary a complex build system to use it. Just install Python and the required libraries, which means it is a bunch of downloads of packages from the web and you are ready to go.

The manufacturer has to provide a `.cfg` configuration file that describes how to drive your motion system.

Aside from Python, when you install Klipper you have a C source code that needs to be configured, build and installed on the MCU. Because the main CPU has a Linux system it also contains a C compiler, which is used to do this steps. This creates a `Klipper.bin` file.  
This file has to be flashed on the MCU. 

On the Artillery SideWinder X4 series this MCU is a STM32F402, connected through an USB link. The USB protocol used to flash devices is called DFU, which is natively supported on the STM32F4xx series. To enter this mode, we have to switch some control pins of the main CPU.

When the MCU enter DFU mode you use an open source software called `dfu-util` to read or write MCU memory. This tool is already installed on your printer.


# Procedure to Backup your MCU Flash Memory

Follow the next steps to create a backup of your MCU memory.

## Enter the SSH Terminal

You have to enter the SSH terminal so you can use the Linux installation of your printer.  
For details see the [SSH Access](SSH-Access) article.

## Entering Super User Mode

To perform hardware operations it is necessary to use the super user. Also, be sure to use the `mks` home directory:

```sh
sudo -i
cd /home/mks
```

## Stopping Klipper and the Printer UI

Your printer has a recovery procedure that will try to fix your installation if some crucial services stops for an unknown reason.

So, before we start you have to stop the **Klipper** and the **MakerBase Client** services.

```sh
systemctl stop makerbase-client.service
systemctl stop klipper.service
```

Note that after this command, the touchscreen of your printer does not respond anymore.

## Configure GPIO of the RK3328 CPU

TO drive the MCU pins needed to enable DFU mode we have to configure two pins of the RockChip RK3328 CPU. This is the Linux CPU you are currently logged in.

```sh
echo out > /sys/class/gpio/gpio83/direction
echo out > /sys/class/gpio/gpio86/direction
```

## Enabling STM32 DFU Mode

Ok, now we have to set **GPIO:86** to high to enable DFU mode. Then toggle **GPIO:83** to reset the MCU:

```sh
echo 0 > /sys/class/gpio/gpio86/value
# Wait at at least 0.5 sec before commanding the next line
echo 0 > /sys/class/gpio/gpio83/value
# Wait at at least 0.5 sec before commanding the next line
echo 1 > /sys/class/gpio/gpio83/value
```

## Verifying if DFU Mode is Active

Ok, although not necessary, it is good to check if DFU mode was correctly enabled:

```sh
dfu-util -l
```

This will show a result similar like this:

```
dfu-util 0.9

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2016 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

Found DFU: [0483:df11] ver=2200, devnum=4, cfg=1, intf=0, path="1-1", alt=3, name="@Device Feature/0xFFFF0000/01*004 e", serial="************"
Found DFU: [0483:df11] ver=2200, devnum=4, cfg=1, intf=0, path="1-1", alt=2, name="@OTP Memory /0x1FFF7800/01*512 e,01*016 e", serial="************"
Found DFU: [0483:df11] ver=2200, devnum=4, cfg=1, intf=0, path="1-1", alt=1, name="@Option Bytes  /0x1FFFC000/01*016 e", serial="************"
Found DFU: [0483:df11] ver=2200, devnum=4, cfg=1, intf=0, path="1-1", alt=0, name="@Internal Flash  /0x08000000/04*016Kg,01*064Kg,01*128Kg", serial="************"
```

The last line confirms that the internal flash is located in address `0x08000000`.

## Backing up your firmware

Because Klipper firmware fits in the 64KB boundaries, the following command will read **64KB** from the `0x08000000` address:

```sh
dfu-util -a 0 -i 0 -s 0x08000000:0x10000 -U test.bin
```

Note that this is very fast. 

> If for any reason, you want to repeat the command, you have to remove the file with the `rm test.bin` command.

## Disabling the DFU mode

To disable the DFU mode you have to invert the state of the `GPIO:86` pin:

```sh
echo 1 > /sys/class/gpio/gpio86/value
```

Also reset the MCU, so it restart in normal run mode:

```sh
echo 0 > /sys/class/gpio/gpio83/value
# Wait at at least 0.5 sec before commanding the next line
echo 1 > /sys/class/gpio/gpio83/value
```

## Reactivate Printer Services

Finally, you have to reenable your printer services, so you can use it in a normal way:

```sh
systemctl start klipper.service
systemctl start makerbase-client.service
```

Note that after a couple of seconds, your touchscreen will respond again.

# Some Final Considerations

You can install **WinSCP** on Windows, to access your printer using SSH and retrieve your files.

If you inspect the `Test.bin` file with an hex viewer, you will notice that most of the file is in an erased state (bytes with `0xff` value). If you don't have one, look for the **HxD** tool.

Also if you use a file compare tool, selecting `/home/mks/Klipper.bin` and `/home/mks/test.bin` you will see that the area having contents are identical. The difference is only the size of the file, where on our copy is filled with empty `0xff` bytes.

On a traditional Klipper system the MCU contains a *bootloader* that implement the flash write processes. This can be through a file in a Flash Disk, like on printers that allow to switch between Klipper or Marlin. Since the Artillery uses a modern MCU, DFU is an embedded feature and no *bootloader* is required.  
This means that Klipper has to be compiled using the base address of the flash, which is `0x08000000`.

As already mentioned, these instructions are the base for a Klipper update, which I am not willing to do, since I can't see a profit, for a very traditional hardware like in the SW X4 Pro.

Stopping both mentioned services will cancel the internal recovery that will enter an infinite loop and brick the printer. Once both sides of Klipper are up to date, I bet you can restart the services and things are normal again, but with an updated Klipper.

Again, I could possibly try this myself and write an article on how to do that. If you are willing to do it yourself and things go wrong, don't blame. Information here is free and I keep them because I tend to forget about the details after a time.  
I do not profit financially in any means, so again: don't blame me. But if you need assistance, you can contact me in the Facebook group for the Artillery SW X4.
