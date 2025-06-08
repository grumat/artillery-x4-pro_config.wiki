This article show an alternate way to SSH to access your Linux environment.


# Initial Considerations

This method is recommended to access your Linux without having network access. The main issue that I found with this approach is documentation. All sources I could find statues that the required connection uses 1,500,000 BAUD. What happens is that bits are lost and lots of transmission errors happens. 

I started verifying connection cables and shielding without improvements. Another source tells that using 115200 will also works. This really solved the connection errors, but sadly this is a bit too slow.

Remembering my old serial port days I recall that serial ports are tight to the 3,686,400 crystal commonly used on the 8-bit era. This is a *beloved frequency* [because it has many divisors](https://numbermatics.com/n/3686400/) and the reason that so many micro-controllers used it or, one of its multiples.  
In other words, this particular clock value allows many clock options for connected peripherals. In the case of the serial port, if you divide it by 32 you get the classic 115,200 BAUD.

Why am I talking this? Because I know that an USART (the name of the subsystem of a micro-controller that performs serial communication) is very sensitive to clock frequency. My immediate question: I cannot divide 1,500,000 by 115,200. Also 9,600 is not possible &mdash; yeah, 9,600 is ancient, nowadays.  
So finally, if you truncate 1,500,000 to the nearest multiple of 115,200 you end up with 1,497,600... and *bingo* this baud rate just works!.


# Prerequisites

The following requisites are necessary.

## USB-C Cable

You need a USB-A to USB-C cable to connect your PC to your printer.

![USB-A to USB-C](https://media.rs-online.com/R2133135-01.jpg)

> Most modern computers have also USB-C ports. In this case a USB-C to USB-C cable is also valid.

## PuTTY Terminal

Download [PuTTY](https://www.putty.org/) from its [website](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). For most users, the **64-bit x86** is the option to go. 

![PuTTY](https://upload.wikimedia.org/wikipedia/commons/thumb/3/30/PuTTY_Icon_upstream.svg/1200px-PuTTY_Icon_upstream.svg.png)

Install it on your PC.


# Configuration

Turn your printer on and wait until it boots.

Connect the USB-C Cable to the USB-C port on the front of it. The other end of the cable you connect to a free USB port on your computer.

## Check Device Manager For COM Port Number

Open device manager.

![open-device-manager.jpg](images/open-device-manager.jpg)

Now navigate to the Device manager tab and search for **Ports (COM & LPT)**:

Now take note of the name of the Printers serial port. In my case it is the **COM3** (*USB-SERIAL CH340(COM3)*):

![device-manager.jpg](images/device-manager.jpg)

### Common Issues

There are some caveats regarding serial ports that I like to cover briefly.

#### Driver installation

Sometimes it is necessary to have a driver installed to use the newly inserted serial port. This will show a yellow mark on the incomplete device.

Try using Windows Update and see if it installs the driver for you.

If this doesn't work search google for `CH340 drivers`. There are quite a lot instructions there because these chinese chips are very common.

#### Multiple ports

You may have more ports installed on your computer and unsure what is the correct port.

To address any doubts, while watching this list, remove the cable connecting your printer and wait until the list refreshes. The port that disappears is the one you want. 

Connect the cable back and confirm the port reappears.


#### Port Number Changes

A quite common issue happens when you connect your USB cable to another port in your computer. Windows may assign another port value like COM4, COM5, ...

You have to check the new value and change the PuTTY configuration accordingly. 

My advice here is use always the same USB port to avoid this issue.


#### Port Number Above COM9

If you are a tinkerer you probably handle with many serial ports. A common issue happens when you surpasses the port "COM9". That means COM10, COM1, ...

Because of a limitation of old DOS environment (a long time ago) COM ports are limited to 9. But Windows supports it in a another subtle way. You have to call it by it's Windows device name which is `\\.\COM10`, `\\.\COM11`, `\\.\COM12`, `\\.\COM13`, ...


# Connection Using PuTTY

Open PuTTY and configure your connection like shown below:

![putty-com.jpg](images/putty-com.jpg)

Import here:
- Select first the **Serial** radio button
- Type the name of your COM port. In my case `COM3`, but could be `COM4`, `COM5`, ...  `\\.\COM10`, `\\.\COM11`, ...
- For the speed type `1497600`

To start the connection, click the **[Open]** button.

You will see a black screen of the PuTTY terminal and no other messages. 

> Actually the login prompt has happened when boot finishes, therefore you can't see the prompt after this happened.

User account is the Linux account, which is the same as on the SSH case. Type `mks`.
The terminal should prompt for the password. Likewise, use `makerbase`.

Now you should receive the OS greetings screen similar like this:

![com-terminal.jpg](images/com-terminal.jpg)

> In that picture we can see missing chars, like I described at the beginning. I barely recognize the `mkspi` logo.

Next, I will cover some examples.


## Example 1: Home Directory of your Klipper Installation

Usually you have to manage things inside your Klipper directory. This is the `/home/mks`.

To check your current directory, type `pwd`:

```sh
mks@mkspi:~$ pwd
/home/mks
```

As the picture shown, the default login directory is `/home/mks`. 

If not, you can change the directory typing the `cd /home/mks`:

```
mks@mkspi:~$ cd /home/mks
```

To list the contents type:

```sh
mks@mkspi:~$ ls
```
You get the list of files: 

```
60-usbmount.rules             kiauh                   obico.tar
99-makerbase-automount.rules  klipper                 Pictures
cache_cleaned                 klipper.bin             plotly-env
clear_plr.sh                  klipper_config          plr.sh
Desktop                       klipper_logs            printer_data
Documents                     klippy-env              probe_accuracy
Downloads                     libColPic.so            Public
elegoo-fix.service            makerbase-byid.service  simage_space
fix_ready                     mjpg-streamer           Templates
fluidd                        mks_plr_height          tjc
gcode_files                   moonraker               update_3b3bdc8.deb
gene4.py                      moonraker-env           update_50701cc.deb
get_id                        moonraker-obico-env     update_f263f3d.deb
get_id.cpp                    moonraker-obico-master  Videos
gpio-monitor.service          moonraker_updated
gpio-monitor.sh               Music
```

> *Look carefully to this list. There is a file called `elegoo-fix.service`! It refers to a file on the root directory which also refer to elegoo specific stuff. In my opinion, Makerbase offers software support services for most 3D printer brands. Specially, SOVOL, ELEGOO, Artillery, QIDI and many others that I already backtracked. From what I found on github, SOVOL and QIDI are the brands that minimally honors GPL license.* 


## Example 2: Checking free disk space

To check free disk space:

```sh
mks@mkspi:~$ df -h
```

Which reports something like this:

```
Filesystem      Size  Used Avail Use% Mounted on
udev            417M     0  417M   0% /dev
tmpfs            98M   11M   88M  11% /run
/dev/mmcblk1p2   29G  7.9G   21G  28% /
tmpfs           489M     0  489M   0% /dev/shm
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
tmpfs           489M     0  489M   0% /sys/fs/cgroup
tmpfs           489M  4.0K  489M   1% /tmp
/dev/mmcblk1p1  256M  107M  150M  42% /boot
/dev/zram1       49M   31M   15M  69% /var/log
tmpfs            98M     0   98M   0% /run/user/1000
tmpfs            98M     0   98M   0% /run/user/0
```

> There are many *file-systems* installed on your printer. The `/dev/mmcblk1p1` and `/dev/mmcblk1p2` refers two both partitions of your eMMC.  
Note that in my case I bought a 32GB eMMC on AliExpress so I can have much more space for an attractive price.


## Example 3: Basic Crash Recovery

One of the most common reason for boot crashes on this printer is caused by system running out of disk space. 

The printer is delivered with 8GB. I've upgraded my printer with 32GB and the command shown on **Example 2** already called my attention.

The file-system root mount point "`/`", shows "`/dev/mmcblk1p2 29G 7.9G 21G 28% /`", indicates that in my case I have enough free disk space. But this same `7.9G` on an unmodified printer would mean **a very critical situation** or even a **complete disaster**.

Linux needs space to work correctly.

The typical user, just prints continuously without purging old `.gcode` files. One day he/she will fill all free space and bye... no more boot!

Even when the printer seems to be frozen, there are good chances that the serial terminal can still be used.

The following list of commands will wipe all unnecessary stuff you have on your system, which includes any existing `.gcode` file and thumbnails used on printers display:

```sh
rm -f /home/mks/gcode_files/*
rm -f /home/mks/gcode_files/.thumbs/*
find /home/mks/klipper_config/printer-20*.cfg -mtime +30 -exec rm -f {} \;
rm -f /home/mks/klipper_logs/timelapse/*
sudo rm -f /home/mks/simage_space/*
```

> **NOTE 1:** *The last command will ask for the users password. like always type `makerbase`.*  
> **NOTE 2:** *In the case one of this commands does not find files to erase, an error is issued. They can be just ignored.*


After these commands you should have new free disk values. So type:

```sh
df -h
```

And we see how good was the improvement:

```sh
Filesystem      Size  Used Avail Use% Mounted on
udev            417M     0  417M   0% /dev
tmpfs            98M   11M   88M  11% /run
/dev/mmcblk1p2   29G  6.2G   22G  22% /
tmpfs           489M     0  489M   0% /dev/shm
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
tmpfs           489M     0  489M   0% /sys/fs/cgroup
tmpfs           489M  4.0K  489M   1% /tmp
/dev/mmcblk1p1  256M  107M  150M  42% /boot
/dev/zram1       49M   27M   19M  59% /var/log
tmpfs            98M     0   98M   0% /run/user/0
tmpfs            98M     0   98M   0% /run/user/1000
```

So if you are doing crash recovery and your printer was frozen, I really hope this could help you. Now follow **Example 4** to enter root account and reboot your printer, following **Example 7**.


## Example 4: Activating root Account

For administrative access you have to be the `root` user.

```sh
sudo -i
```

Type `makerbase` if it asks a password.


## Example 5: Manually Configuring Your WIFI Connection

If for any reason you don't have access to the network because of malfunctioning panel follow this brief instructions:

Use your preferred editor to create/edit the `/etc/netplan/30-wifis-dhcp.yaml`.

It should look like this:

```
network:
  version: 2
  renderer: networkd
  wifis:
    wlan0:
      dhcp4: true
      dhcp6: true
      access-points:
        "Your-SSID":
          password: "your-password"
```

Edit the `access-points` and `password` lines and add the name of your WIFI network and the password to access it.

> Normally use `pico` or `nano` as text editor.

Because Netplan requires exclusive root access:

```sh
chmod 600 /etc/netplan/*.yaml
```

The run:

```sh
netplan try
```

This should be enough to connect. Press `[ENTER]` to accept the configuration.


## Example 6: Reflashing MCU with the Original Firmware

If you follow the [Klipper Update](Klipper-Update) article and for whatever reason wants to return to factory default installation, you have to reflash your eMMC with the Factory Image.

As soon as you turn your printer on you printer will freeze on the boot screen, because the old Klipper doesn't want to play with a newer version of the MCU software. This isn't told anywhere; it just freezes.

By using the USB-C cable and the terminal connection, you have access to your printer and the chance to recover the old firmware, following this steps:

```sh
# Enter super-user domain
sudo -i
# Enable access to the GPIO pins
echo out > /sys/class/gpio/gpio83/direction
echo out > /sys/class/gpio/gpio86/direction
```

Enter DFU mode, by toggling control line properly:

```sh
echo 0 > /sys/class/gpio/gpio86/value
# Wait at at least 0.5 sec before commanding the next line
echo 0 > /sys/class/gpio/gpio83/value
# Wait at at least 0.5 sec before commanding the next line
echo 1 > /sys/class/gpio/gpio83/value
```

```sh
dfu-util -l
```

This should detect DFU devices.

To flash the factory firmware, write the following command

```sh
dfu-util -a 0 -i 0 -s 0x08000000:0x10000 -D /home/mks/klipper.bin
```

To release the MCU from DFU mode, type the following command:

```sh
echo 1 > /sys/class/gpio/gpio86/value
```

Also reset the MCU, so it restart in normal run mode:

```sh
echo 0 > /sys/class/gpio/gpio83/value
# Wait at at least 0.5 sec before commanding the next line
echo 1 > /sys/class/gpio/gpio83/value
```

Now the factory default firmware is running. To properly continue, follow the Example 7 to reboot your printer.


## Example 7: Rebooting Linux

To finalize this article and because you don't have access to the boot messages using SSH I did a reboot using the terminal. As a root user the command is:

```sh
mks@mkspi:~$ reboot
```

You receive all the boot log messages, that I disclose below:

```
[ 3343.809605] watchdog: watchdog0: watchdog did not stop!
[ 3344.222669] reboot: Restarting system
INFO:    PSCI Power Domain Map:
INFO:      Domain Node : Level 2, parent_node -1, State ON (0x0)
INFO:      Domain Node : Level 1, parent_node 0, State ON (0x0)
INFO:      Domain Node : Level 0, parent_node 0, State ON (0x0)
INFO:      Domain Node : Level 0, parent_node 0, State ON (0x0)
INFO:      CPU Node : MPID 0x0, parent_node 1, State ON (0x0)
INFO:      CPU Node : MPID 0x1, parent_node 1, State ON (0x0)
INFO:      CPU Node : MPID 0x2, parent_node 1, State ON (0x0)
INFO:      CPU Node : MPID 0x3, parent_node 1, State ON (0x0)
DDR version 1.16 20190528
ID:0x805 N
In
SRX
DDR3
333MHz
Bus Width=32 Col=10 Bank=8 Row=15 CS=1 Die Bus-Width=16 Size=1024MB
ddrconfig:1
OUT
Boot1 Release Time: May 13 2019 17:34:36, version: 2.50
ChipType = 0x11, 310
mmc2:cmd19,100
SdmmcInit=2 0
BootCapSize=2000
UserCapSize=29600MB
FwPartOffset=2000 , 2000
SdmmcInit=0 NOT PRESENT
StorageInit ok = 10760
Raw SecureMode = 0
SecureInit read PBA: 0x4
SecureInit read PBA: 0x404
SecureInit read PBA: 0x804
SecureInit read PBA: 0xc04
SecureInit read PBA: 0x1004
SecureInit ret = 0, SecureMode = 0
atags_set_bootdev: ret:(0)
GPT 0x337a9f0 signature is wrong
recovery gpt...
GPT 0x337a9f0 signature is wrong
recovery gpt fail!
LoadTrust Addr:0x4000
No find bl30.bin
No find bl32.bin
Load uboot, ReadLba = 2000
Load OK, addr=0x200000, size=0xae7a8
RunBL31 0x40000
INFO:    Preloader serial: 2
NOTICE:  BL31: v1.3(debug):403e0b816
NOTICE:  BL31: Built : 14:13:08, Aug 11 2020
NOTICE:  BL31:Rockchip release version: v1.3
INFO:    ARM GICv2 driver initialized
INFO:    Using opteed sec cpu_context!
INFO:    boot cpu mask: 1
INFO:    plat_rockchip_pmu_init: pd status 0xe
INFO:    BL31: Initializing runtime services
WARNING: No OPTEE provided by BL2 boot loader, Booting device without OPTEE initialization. SMC`s destined for OPTEE will return SMC_UNK
ERROR:   Error initializing runtime service opteed_fast
INFO:    BL31: Preparing for EL3 exit to normal world
INFO:    Entry point address = 0x200000
INFO:    SPSR = 0x3c9


U-Boot 2021.07-armbian (Jul 25 2022 - 01:50:32 +0000)

Model: Makerbase mkspi
DRAM:  1022 MiB
PMIC:  RK8050 (on=0x40, off=0x00)
MMC:   mmc@ff500000: 1, mmc@ff520000: 0
Loading Environment from MMC... Card did not respond to voltage select! : -110
*** Warning - No block device, using default environment

In:    serial@ff130000
Out:   serial@ff130000
Err:   serial@ff130000
Model: Makerbase mkspi
Net:   eth1: ethernet@ff550000
Hit any key to stop autoboot:  0
Card did not respond to voltage select! : -110
switch to partitions #0, OK
mmc0(part 0) is current device
Scanning mmc 0:1...
Found /extlinux/extlinux.conf
Retrieving file: /extlinux/extlinux.conf
334 bytes read in 4 ms (81.1 KiB/s)
1:      Armbian
Retrieving file: /uInitrd
12587616 bytes read in 282 ms (42.6 MiB/s)
Retrieving file: /Image
30327296 bytes read in 676 ms (42.8 MiB/s)
append: root=UUID=5dcae443-0796-4029-ae6c-bf5bd2a37067 console=uart8250,mmio32,0xff130000 console=tty0 rootflags=data=writeback rw no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 bootsplash.bootfile=bootsplash.armbian
Retrieving file: /dtb/rockchip/rk3328-roc-cc.dtb
65355 bytes read in 7 ms (8.9 MiB/s)
Moving Image from 0x2080000 to 0x2200000, end=3f90000
## Loading init Ramdisk from Legacy Image at 06000000 ...
   Image Name:   uInitrd
   Image Type:   AArch64 Linux RAMDisk Image (gzip compressed)
   Data Size:    12587552 Bytes = 12 MiB
   Load Address: 00000000
   Entry Point:  00000000
   Verifying Checksum ... OK
## Flattened Device Tree blob at 01f00000
   Booting using the fdt blob at 0x1f00000
   Loading Ramdisk to 3d329000, end 3df2a220 ... OK
   Loading Device Tree to 000000003d316000, end 000000003d328f4a ... OK

Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x410fd034]
[    0.000000] Linux version 5.16.20-rockchip64 (root@kenneth) (aarch64-linux-gnu-gcc (GNU Toolchain for the A-profile Architecture 8.3-2019.03 (arm-rel-8.36)) 8.3.0, GNU ld (GNU Toolchain for the A-profile Architecture 8.3-2019.03 (arm-rel-8.36)) 2.32.0.20190321) #trunk SMP PREEMPT Mon Jul 25 01:58:45 UTC 2022
[    0.000000] Machine model: Makerbase mks-pi
[    0.000000] earlycon: uart8250 at MMIO32 0x00000000ff130000 (options '')
[    0.000000] printk: bootconsole [uart8250] enabled
[    0.000000] efi: UEFI not found.
[    0.000000] NUMA: No NUMA configuration found
[    0.000000] NUMA: Faking a node at [mem 0x0000000000200000-0x000000003fffffff]
[    0.000000] NUMA: NODE_DATA [mem 0x3fdb1040-0x3fdb2fff]
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000000200000-0x000000003fffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000000200000-0x000000003fffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000000200000-0x000000003fffffff]
[    0.000000] On node 0, zone DMA: 512 pages in unavailable ranges
[    0.000000] cma: Reserved 128 MiB at 0x0000000035000000
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: PSCIv1.0 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: MIGRATE_INFO_TYPE not supported.
[    0.000000] psci: SMC Calling Convention v1.0
[    0.000000] percpu: Embedded 29 pages/cpu s80856 r8192 d29736 u118784
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: detected: ARM erratum 845719
[    0.000000] Fallback order for Node 0: 0
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 257544
[    0.000000] Policy zone: DMA
[    0.000000] Kernel command line: root=UUID=5dcae443-0796-4029-ae6c-bf5bd2a37067 console=uart8250,mmio32,0xff130000 console=tty0 rootflags=data=writeback rw no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 bootsplash.bootfile=bootsplash.armbian
[    0.000000] Dentry cache hash table entries: 131072 (order: 8, 1048576 bytes, linear)
[    0.000000] Inode-cache hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    0.000000] mem auto-init: stack:off, heap alloc:on, heap free:off
[    0.000000] Memory: 852060K/1046528K available (15936K kernel code, 2672K rwdata, 6548K rodata, 4352K init, 592K bss, 63396K reserved, 131072K cma-reserved)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
[    0.000000] trace event string verifier disabled
[    0.000000] rcu: Preemptible hierarchical RCU implementation.
[    0.000000] rcu:     RCU event tracing is enabled.
[    0.000000] rcu:     RCU restricting CPUs from NR_CPUS=256 to nr_cpu_ids=4.
[    0.000000]  Trampoline variant of Tasks RCU enabled.
[    0.000000]  Rude variant of Tasks RCU enabled.
[    0.000000]  Tracing variant of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 25 jiffies.
[    0.000000] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=4
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] Root IRQ handler: gic_handle_irq
[    0.000000] GIC: Using split EOI/Deactivate mode
[    0.000000] random: get_random_bytes called from start_kernel+0x808/0x9ec with crng_init=0
[    0.000000] arch_timer: cp15 timer(s) running at 24.00MHz (phys).
[    0.000000] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x588fe9dc0, max_idle_ns: 440795202592 ns
[    0.000001] sched_clock: 56 bits at 24MHz, resolution 41ns, wraps every 4398046511097ns
[    0.002225] Console: colour dummy device 80x25
[    0.002651] printk: console [tty0] enabled
[    0.003041] printk: bootconsole [uart8250] disabled
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x410fd034]
[    0.000000] Linux version 5.16.20-rockchip64 (root@kenneth) (aarch64-linux-gnu-gcc (GNU Toolchain for the A-profile Architecture 8.3-2019.03 (arm-rel-8.36)) 8.3.0, GNU ld (GNU Toolchain for the A-profile Architecture 8.3-2019.03 (arm-rel-8.36)) 2.32.0.20190321) #trunk SMP PREEMPT Mon Jul 25 01:58:45 UTC 2022
[    0.000000] Machine model: Makerbase mks-pi
[    0.000000] earlycon: uart8250 at MMIO32 0x00000000ff130000 (options '')
[    0.000000] printk: bootconsole [uart8250] enabled
[    0.000000] efi: UEFI not found.
[    0.000000] NUMA: No NUMA configuration found
[    0.000000] NUMA: Faking a node at [mem 0x0000000000200000-0x000000003fffffff]
[    0.000000] NUMA: NODE_DATA [mem 0x3fdb1040-0x3fdb2fff]
[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x0000000000200000-0x000000003fffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Early memory node ranges
[    0.000000]   node   0: [mem 0x0000000000200000-0x000000003fffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000000200000-0x000000003fffffff]
[    0.000000] On node 0, zone DMA: 512 pages in unavailable ranges
[    0.000000] cma: Reserved 128 MiB at 0x0000000035000000
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] psci: PSCIv1.0 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: MIGRATE_INFO_TYPE not supported.
[    0.000000] psci: SMC Calling Convention v1.0
[    0.000000] percpu: Embedded 29 pages/cpu s80856 r8192 d29736 u118784
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: detected: ARM erratum 845719
[    0.000000] Fallback order for Node 0: 0
[    0.000000] Built 1 zonelists, mobility grouping on.  Total pages: 257544
[    0.000000] Policy zone: DMA
[    0.000000] Kernel command line: root=UUID=5dcae443-0796-4029-ae6c-bf5bd2a37067 console=uart8250,mmio32,0xff130000 console=tty0 rootflags=data=writeback rw no_console_suspend consoleblank=0 fsck.fix=yes fsck.repair=yes net.ifnames=0 bootsplash.bootfile=bootsplash.armbian
[    0.000000] Dentry cache hash table entries: 131072 (order: 8, 1048576 bytes, linear)
[    0.000000] Inode-cache hash table entries: 65536 (order: 7, 524288 bytes, linear)
[    0.000000] mem auto-init: stack:off, heap alloc:on, heap free:off
[    0.000000] Memory: 852060K/1046528K available (15936K kernel code, 2672K rwdata, 6548K rodata, 4352K init, 592K bss, 63396K reserved, 131072K cma-reserved)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
[    0.000000] trace event string verifier disabled
[    0.000000] rcu: Preemptible hierarchical RCU implementation.
[    0.000000] rcu:     RCU event tracing is enabled.
[    0.000000] rcu:     RCU restricting CPUs from NR_CPUS=256 to nr_cpu_ids=4.
[    0.000000]  Trampoline variant of Tasks RCU enabled.
[    0.000000]  Rude variant of Tasks RCU enabled.
[    0.000000]  Tracing variant of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 25 jiffies.
[    0.000000] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=4
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] Root IRQ handler: gic_handle_irq
[    0.000000] GIC: Using split EOI/Deactivate mode
[    0.000000] random: get_random_bytes called from start_kernel+0x808/0x9ec with crng_init=0
[    0.000000] arch_timer: cp15 timer(s) running at 24.00MHz (phys).
[    0.000000] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x588fe9dc0, max_idle_ns: 440795202592 ns
[    0.000001] sched_clock: 56 bits at 24MHz, resolution 41ns, wraps every 4398046511097ns
[    0.002225] Console: colour dummy device 80x25
[    0.002651] printk: console [tty0] enabled
[    0.003041] printk: bootconsole [uart8250] disabled
[    0.003656] Calibrating delay loop (skipped), value calculated using timer frequency.. 48.00 BogoMIPS (lpj=96000)
[    0.003708] pid_max: default: 32768 minimum: 301
[    0.003885] LSM: Security Framework initializing
[    0.003961] Yama: becoming mindful.
[    0.004139] AppArmor: AppArmor initialized
[    0.004334] Mount-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.004379] Mountpoint-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.008324] rcu: Hierarchical SRCU implementation.
[    0.011581] EFI services will not be available.
[    0.012359] smp: Bringing up secondary CPUs ...
[    0.013577] Detected VIPT I-cache on CPU1
[    0.013696] CPU1: Booted secondary processor 0x0000000001 [0x410fd034]
[    0.015099] Detected VIPT I-cache on CPU2
[    0.015204] CPU2: Booted secondary processor 0x0000000002 [0x410fd034]
[    0.016611] Detected VIPT I-cache on CPU3
[    0.016718] CPU3: Booted secondary processor 0x0000000003 [0x410fd034]
[    0.016944] smp: Brought up 1 node, 4 CPUs
[    0.017071] SMP: Total of 4 processors activated.
[    0.017095] CPU features: detected: 32-bit EL0 Support
[    0.017116] CPU features: detected: 32-bit EL1 Support
[    0.017147] CPU features: detected: CRC32 instructions
[    0.037662] CPU: All CPU(s) started at EL2
[    0.037803] alternatives: patching kernel code
[    0.040337] devtmpfs: initialized
[    0.062598] Registered cp15_barrier emulation handler
[    0.062670] Registered setend emulation handler
[    0.063105] clocksource: jiffies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[    0.063195] futex hash table entries: 1024 (order: 4, 65536 bytes, linear)
[    0.070003] pinctrl core: initialized pinctrl subsystem
[    0.071290] DMI not present or invalid.
[    0.072355] NET: Registered PF_NETLINK/PF_ROUTE protocol family
[    0.077473] DMA: preallocated 2048 KiB GFP_KERNEL pool for atomic allocations
[    0.079145] DMA: preallocated 2048 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.082451] DMA: preallocated 2048 KiB GFP_KERNEL|GFP_DMA32 pool for atomic allocations
[    0.082720] audit: initializing netlink subsys (disabled)
[    0.083264] audit: type=2000 audit(0.080:1): state=initialized audit_enabled=0 res=1
[    0.084886] thermal_sys: Registered thermal governor 'fair_share'
[    0.084902] thermal_sys: Registered thermal governor 'bang_bang'
[    0.084937] thermal_sys: Registered thermal governor 'step_wise'
[    0.084961] thermal_sys: Registered thermal governor 'user_space'
[    0.085561] cpuidle: using governor menu
[    0.086116] hw-breakpoint: found 6 breakpoint and 4 watchpoint registers.
[    0.086360] ASID allocator initialised with 65536 entries
[    0.088349] Serial: AMBA PL011 UART driver
[    0.112468] platform ff3c0000.hdmi: Fixing up cyclic dependency with ff370000.vop
[    0.141706] rockchip-gpio ff210000.gpio: probed /pinctrl/gpio@ff210000
[    0.143252] rockchip-gpio ff220000.gpio: probed /pinctrl/gpio@ff220000
[    0.144613] rockchip-gpio ff230000.gpio: probed /pinctrl/gpio@ff230000
[    0.146047] rockchip-gpio ff240000.gpio: probed /pinctrl/gpio@ff240000
[    0.175281] HugeTLB registered 1.00 GiB page size, pre-allocated 0 pages
[    0.175344] HugeTLB registered 32.0 MiB page size, pre-allocated 0 pages
[    0.175377] HugeTLB registered 2.00 MiB page size, pre-allocated 0 pages
[    0.175407] HugeTLB registered 64.0 KiB page size, pre-allocated 0 pages
[    0.176762] cryptd: max_cpu_qlen set to 1000
[    0.244744] raid6: neonx8   gen()  1042 MB/s
[    0.312905] raid6: neonx8   xor()   775 MB/s
[    0.381065] raid6: neonx4   gen()  1073 MB/s
[    0.449199] raid6: neonx4   xor()   769 MB/s
[    0.517365] raid6: neonx2   gen()  1009 MB/s
[    0.585499] raid6: neonx2   xor()   708 MB/s
[    0.653638] raid6: neonx1   gen()   885 MB/s
[    0.721796] raid6: neonx1   xor()   608 MB/s
[    0.789940] raid6: int64x8  gen()   745 MB/s
[    0.858160] raid6: int64x8  xor()   391 MB/s
[    0.926253] raid6: int64x4  gen()   830 MB/s
[    0.994399] raid6: int64x4  xor()   424 MB/s
[    1.062557] raid6: int64x2  gen()   708 MB/s
[    1.130705] raid6: int64x2  xor()   374 MB/s
[    1.198851] raid6: int64x1  gen()   526 MB/s
[    1.266984] raid6: int64x1  xor()   274 MB/s
[    1.267012] raid6: using algorithm neonx4 gen() 1073 MB/s
[    1.267037] raid6: .... xor() 769 MB/s, rmw enabled
[    1.267062] raid6: using neon recovery algorithm
[    1.270316] iommu: Default domain type: Translated
[    1.270370] iommu: DMA domain TLB invalidation policy: strict mode
[    1.273875] vgaarb: loaded
[    1.274828] SCSI subsystem initialized
[    1.275819] usbcore: registered new interface driver usbfs
[    1.275936] usbcore: registered new interface driver hub
[    1.276029] usbcore: registered new device driver usb
[    1.276993] pps_core: LinuxPPS API ver. 1 registered
[    1.277023] pps_core: Software ver. 5.3.6 - Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    1.277085] PTP clock support registered
[    1.277471] EDAC MC: Ver: 3.0.0
[    1.279954] NetLabel: Initializing
[    1.280005] NetLabel:  domain hash size = 128
[    1.280026] NetLabel:  protocols = UNLABELED CIPSOv4 CALIPSO
[    1.280189] NetLabel:  unlabeled traffic allowed by default
[    1.281144] clocksource: Switched to clocksource arch_sys_counter
[    1.388692] VFS: Disk quotas dquot_6.6.0
[    1.388860] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    1.390648] AppArmor: AppArmor Filesystem Enabled
[    1.405775] NET: Registered PF_INET protocol family
[    1.406127] IP idents hash table entries: 16384 (order: 5, 131072 bytes, linear)
[    1.408077] tcp_listen_portaddr_hash hash table entries: 512 (order: 1, 8192 bytes, linear)
[    1.408213] TCP established hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    1.408522] TCP bind hash table entries: 8192 (order: 5, 131072 bytes, linear)
[    1.408746] TCP: Hash tables configured (established 8192 bind 8192)
[    1.409040] UDP hash table entries: 512 (order: 2, 16384 bytes, linear)
[    1.409186] UDP-Lite hash table entries: 512 (order: 2, 16384 bytes, linear)
[    1.409591] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    1.409671] NET: Registered PF_XDP protocol family
[    1.409711] PCI: CLS 0 bytes, default 64
[    1.410629] Trying to unpack rootfs image as initramfs...
[    1.425486] hw perfevents: enabled with armv8_cortex_a53 PMU driver, 7 counters available
[    1.426482] kvm [1]: IPA Size Limit: 40 bits
[    1.429101] kvm [1]: vgic interrupt IRQ9
[    1.429548] kvm [1]: Hyp mode initialized successfully
[    1.433701] Initialise system trusted keyrings
[    1.433830] Key type blacklist registered
[    1.434502] workingset: timestamp_bits=44 max_order=18 bucket_order=0
[    1.446589] zbud: loaded
[    1.449895] squashfs: version 4.0 (2009/01/31) Phillip Lougher
[    1.451463] fuse: init (API version 7.35)
[    1.454264] integrity: Platform Keyring initialized
[    1.525962] xor: measuring software checksum speed
[    1.534184]    8regs           :  1218 MB/sec
[    1.541374]    32regs          :  1401 MB/sec
[    1.550669]    arm64_neon      :  1073 MB/sec
[    1.550722] xor: using function: 32regs (1401 MB/sec)
[    1.550761] Key type asymmetric registered
[    1.550785] Asymmetric key parser 'x509' registered
[    1.551191] Block layer SCSI generic (bsg) driver version 0.4 loaded (major 246)
[    1.551679] io scheduler mq-deadline registered
[    1.551722] io scheduler kyber registered
[    1.552141] io scheduler bfq registered
[    1.579559] dma-pl330 ff1f0000.dma-controller: Loaded driver for PL330 DMAC-241330
[    1.579634] dma-pl330 ff1f0000.dma-controller:       DBUFF-128x8bytes Num_Chans-8 Num_Peri-20 Num_Events-16
[    1.586860] Serial: 8250/16550 driver, 8 ports, IRQ sharing disabled
[    1.592889] ff110000.serial: ttyS0 at MMIO 0xff110000 (irq = 19, base_baud = 1500000) is a 16550A
[    1.595084] ff120000.serial: ttyS1 at MMIO 0xff120000 (irq = 20, base_baud = 1500000) is a 16550A
[    1.597110] ff130000.serial: ttyS2 at MMIO 0xff130000 (irq = 21, base_baud = 1500000) is a 16550A
[    1.691930] printk: console [ttyS2] enabled
[    1.694473] Serial: AMBA driver
[    1.697043] rockchip-vop ff370000.vop: Adding to iommu group 2
[    1.722473] loop: module loaded
[    1.730829] enter spi_setup
[    1.731134] spi_setup, spi->max_speed_hz:5000000, spi->controller->max_speed_hz:50000000
[    1.731899] exit spi_setup, max_speed_hz:5000000
[    1.733772] enter spi_match_device
[    1.734135] spi_match_device:of_driver_match_device
[    1.734841] Enter spi_probe, dev->of_node:/spi@ff190000/spi_for_cs0@0
[    1.735480] spi_probe, of_clk_set_defaults:0
[    1.735914] spi_probe, dev_pm_domain_attach:0
[    1.736745] spi_probe, sdrv->probe:0
[    1.737346] enter spi_setup
[    1.737629] spi_setup, spi->max_speed_hz:5000000, spi->controller->max_speed_hz:50000000
[    1.738389] exit spi_setup, max_speed_hz:5000000
[    1.740127] enter spi_match_device
[    1.740475] spi_match_device:of_driver_match_device
[    1.741291] Enter spi_probe, dev->of_node:/spi@ff190000/spi_for_cs1@1
[    1.741949] spi_probe, of_clk_set_defaults:0
[    1.742381] spi_probe, dev_pm_domain_attach:0
[    1.743156] spi_probe, sdrv->probe:0
[    1.746783] tun: Universal TUN/TAP device driver, 1.6
[    1.749240] thunder_xcv, ver 1.0
[    1.749675] thunder_bgx, ver 1.0
[    1.750051] nicpf, ver 1.0
[    1.751687] e1000e: Intel(R) PRO/1000 Network Driver
[    1.752159] e1000e: Copyright(c) 1999 - 2015 Intel Corporation.
[    1.752815] igb: Intel(R) Gigabit Ethernet Network Driver
[    1.753350] igb: Copyright (c) 2007-2014 Intel Corporation.
[    1.753961] igbvf: Intel(R) Gigabit Virtual Function Network Driver
[    1.754539] igbvf: Copyright (c) 2009 - 2012 Intel Corporation.
[    1.755591] sky2: driver version 1.30
[    1.757093] VFIO - User Level meta-driver version: 0.3
[    1.761784] dwc2 ff580000.usb: supply vusb_d not found, using dummy regulator
[    1.762759] dwc2 ff580000.usb: supply vusb_a not found, using dummy regulator
[    1.776598] dwc2 ff580000.usb: DWC OTG Controller
[    1.777103] dwc2 ff580000.usb: new USB bus registered, assigned bus number 1
[    1.777918] dwc2 ff580000.usb: irq 50, io mem 0xff580000
[    1.778830] usb usb1: New USB device found, idVendor=1d6b, idProduct=0002, bcdDevice= 5.16
[    1.779600] usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    1.780270] usb usb1: Product: DWC OTG Controller
[    1.780706] usb usb1: Manufacturer: Linux 5.16.20-rockchip64 dwc2_hsotg
[    1.781383] usb usb1: SerialNumber: ff580000.usb
[    1.782959] hub 1-0:1.0: USB hub found
[    1.783420] hub 1-0:1.0: 1 port detected
[    1.786073] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    1.786808] ehci-pci: EHCI PCI platform driver
[    1.787302] ehci-platform: EHCI generic platform driver
[    1.790839] ehci-platform ff5c0000.usb: EHCI Host Controller
[    1.791465] ehci-platform ff5c0000.usb: new USB bus registered, assigned bus number 2
[    1.792434] ehci-platform ff5c0000.usb: irq 51, io mem 0xff5c0000
[    1.805235] ehci-platform ff5c0000.usb: USB 2.0 started, EHCI 1.00
[    1.806380] usb usb2: New USB device found, idVendor=1d6b, idProduct=0002, bcdDevice= 5.16
[    1.807166] usb usb2: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    1.807837] usb usb2: Product: EHCI Host Controller
[    1.808292] usb usb2: Manufacturer: Linux 5.16.20-rockchip64 ehci_hcd
[    1.808885] usb usb2: SerialNumber: ff5c0000.usb
[    1.810449] hub 2-0:1.0: USB hub found
[    1.810897] hub 2-0:1.0: 1 port detected
[    1.812179] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    1.812815] ohci-pci: OHCI PCI platform driver
[    1.813415] ohci-platform: OHCI generic platform driver
[    1.814810] ohci-platform ff5d0000.usb: Generic Platform OHCI controller
[    1.815478] ohci-platform ff5d0000.usb: new USB bus registered, assigned bus number 3
[    1.816465] ohci-platform ff5d0000.usb: irq 52, io mem 0xff5d0000
[    1.877643] usb usb3: New USB device found, idVendor=1d6b, idProduct=0001, bcdDevice= 5.16
[    1.878449] usb usb3: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    1.879118] usb usb3: Product: Generic Platform OHCI controller
[    1.879663] usb usb3: Manufacturer: Linux 5.16.20-rockchip64 ohci_hcd
[    1.880255] usb usb3: SerialNumber: ff5d0000.usb
[    1.881857] hub 3-0:1.0: USB hub found
[    1.882346] hub 3-0:1.0: 1 port detected
[    1.884833] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.885462] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 4
[    1.886517] xhci-hcd xhci-hcd.0.auto: hcc params 0x0220fe64 hci version 0x110 quirks 0x0000000002010010
[    1.887505] xhci-hcd xhci-hcd.0.auto: irq 53, io mem 0xff600000
[    1.888924] usb usb4: New USB device found, idVendor=1d6b, idProduct=0002, bcdDevice= 5.16
[    1.890051] usb usb4: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    1.890757] usb usb4: Product: xHCI Host Controller
[    1.891214] usb usb4: Manufacturer: Linux 5.16.20-rockchip64 xhci-hcd
[    1.891805] usb usb4: SerialNumber: xhci-hcd.0.auto
[    1.893614] hub 4-0:1.0: USB hub found
[    1.894099] hub 4-0:1.0: 1 port detected
[    1.895234] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.895784] xhci-hcd xhci-hcd.0.auto: new USB bus registered, assigned bus number 5
[    1.896513] xhci-hcd xhci-hcd.0.auto: Host supports USB 3.0 SuperSpeed
[    1.897393] usb usb5: We don't know the algorithms for LPM for this host, disabling LPM.
[    1.898408] usb usb5: New USB device found, idVendor=1d6b, idProduct=0003, bcdDevice= 5.16
[    1.899175] usb usb5: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    1.899839] usb usb5: Product: xHCI Host Controller
[    1.900290] usb usb5: Manufacturer: Linux 5.16.20-rockchip64 xhci-hcd
[    1.900882] usb usb5: SerialNumber: xhci-hcd.0.auto
[    1.902497] hub 5-0:1.0: USB hub found
[    1.902976] hub 5-0:1.0: 1 port detected
[    1.904405] usbcore: registered new interface driver usb-storage
[    1.908638] mousedev: PS/2 mouse device common for all mice
[    1.910098] SPI driver ads7846 has no spi_device_id for ti,tsc2046
[    1.910705] SPI driver ads7846 has no spi_device_id for ti,ads7843
[    1.911273] SPI driver ads7846 has no spi_device_id for ti,ads7845
[    1.911839] SPI driver ads7846 has no spi_device_id for ti,ads7873
[    1.912434] enter spi_match_device
[    1.912768] of_driver_match_device failed
[    1.913197] dev_node:/spi@ff190000/spi_for_cs0@0, drv_name:ti,tsc2046
[    1.913849] enter spi_match_device
[    1.914180] of_driver_match_device failed
[    1.914549] dev_node:/spi@ff190000/spi_for_cs1@1, drv_name:ti,tsc2046
[    1.916692] i2c_dev: i2c /dev entries driver
[    1.923472] rk808 1-0018: chip id: 0x8050
[    1.934162] rk808-regulator rk808-regulator: there is no dvs0 gpio
[    1.934853] rk808-regulator rk808-regulator: there is no dvs1 gpio
[    1.935438] rk808-regulator rk808-regulator: max buck steps per change: 8
[    1.960598] random: fast init done
[    2.006734] rk808-rtc rk808-rtc: registered as rtc0
[    2.010364] rk808-rtc rk808-rtc: setting system clock to 2016-01-21T09:45:41 UTC (1453369541)
[    2.014917] input: rk805 pwrkey as /devices/platform/ff160000.i2c/i2c-1/1-0018/rk805-pwrkey/input/input0
[    2.023081] dw_wdt ff1a0000.watchdog: No valid TOPs array specified
[    2.028648] sdhci: Secure Digital Host Controller Interface driver
[    2.029294] sdhci: Copyright(c) Pierre Ossman
[    2.029710] Synopsys Designware Multimedia Card Interface Driver
[    2.032278] sdhci-pltfm: SDHCI platform and OF driver helper
[    2.033459] dwmmc_rockchip ff510000.mmc: IDMAC supports 32-bit address mode.
[    2.033687] dwmmc_rockchip ff520000.mmc: IDMAC supports 32-bit address mode.
[    2.034244] dwmmc_rockchip ff510000.mmc: Using internal DMA controller.
[    2.034939] dwmmc_rockchip ff520000.mmc: Using internal DMA controller.
[    2.035443] dwmmc_rockchip ff510000.mmc: Version ID is 270a
[    2.036050] dwmmc_rockchip ff520000.mmc: Version ID is 270a
[    2.036659] dwmmc_rockchip ff510000.mmc: DW MMC controller at irq 47,32 bit host data width,256 deep fifo
[    2.037242] dwmmc_rockchip ff520000.mmc: DW MMC controller at irq 48,32 bit host data width,256 deep fifo
[    2.038542] dwmmc_rockchip ff510000.mmc: allocated mmc-pwrseq
[    2.039369] mmc_host mmc2: card is non-removable.
[    2.040895] ledtrig-cpu: registered to indicate activity on CPUs
[    2.041365] mmc_host mmc1: card is non-removable.
[    2.044265] hid: raw HID events driver (C) Jiri Kosina
[    2.045062] usbcore: registered new interface driver usbhid
[    2.045648] usbhid: USB HID core driver
[    2.052775] mmc_host mmc2: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
[    2.053363] drop_monitor: Initializing network drop monitor service
[    2.055561] NET: Registered PF_INET6 protocol family
[    2.057574] mmc_host mmc1: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
[    2.085271] usb 1-1: new full-speed USB device number 2 using dwc2
[    2.174459] mmc_host mmc1: Bus speed (slot 0) = 150000000Hz (slot req 150000000Hz, actual 150000000HZ div = 0)
[    2.199042] mmc_host mmc2: Bus speed (slot 0) = 50000000Hz (slot req 50000000Hz, actual 50000000HZ div = 0)
[    2.202744] mmc2: new high speed SDIO card at address 0001
[    2.215986] Freeing initrd memory: 12292K
[    2.288070] Segment Routing with IPv6
[    2.288626] In-situ OAM (IOAM) with IPv6
[    2.289303] NET: Registered PF_PACKET protocol family
[    2.290180] 8021q: 802.1Q VLAN Support v1.8
[    2.290756] Key type dns_resolver registered
[    2.293573] registered taskstats version 1
[    2.294004] Loading compiled-in X.509 certificates
[    2.299122] usb 1-1: New USB device found, idVendor=1d50, idProduct=614e, bcdDevice= 1.00
[    2.299937] usb 1-1: New USB device strings: Mfr=1, Product=2, SerialNumber=3
[    2.300615] usb 1-1: Product: stm32f401xc
[    2.300990] usb 1-1: Manufacturer: Klipper
[    2.301105] Loaded X.509 cert 'Build time autogenerated kernel key: 42e5c18a840d4bc611ff9237930a65847e0908cd'
[    2.301445] usb 1-1: SerialNumber: 0E003F000D51313430343330
[    2.308352] zswap: loaded using pool zstd/z3fold
[    2.310608] Key type ._fscrypt registered
[    2.311018] Key type .fscrypt registered
[    2.311383] Key type fscrypt-provisioning registered
[    2.316138] Btrfs loaded, crc32c=crc32c-generic, zoned=yes, fsverity=yes
[    2.317541] Key type encrypted registered
[    2.317989] AppArmor: AppArmor sha1 policy hashing enabled
[    2.428750] rockchip-drm display-subsystem: bound ff370000.vop (ops vop_component_ops)
[    2.430570] dwhdmi-rockchip ff3c0000.hdmi: Detected HDMI TX controller v2.11a with HDCP (inno_dw_hdmi_phy2)
[    2.432868] dwhdmi-rockchip ff3c0000.hdmi: registered DesignWare HDMI I2C bus driver
[    2.433888] dwmmc_rockchip ff520000.mmc: Successfully tuned phase to 209
[    2.434745] mmc1: new HS200 MMC card at address 0001
[    2.435584] rockchip-drm display-subsystem: bound ff3c0000.hdmi (ops dw_hdmi_rockchip_ops)
[    2.437301] mmcblk1: mmc1:0001 A3A551 28.9 GiB
[    2.437326] rockchip-drm display-subsystem: [drm] Cannot find any crtc or sizes
[    2.440267] [drm] Initialized rockchip 1.0.0 20140818 for display-subsystem on minor 0
[    2.443298]  mmcblk1: p1 p2
[    2.445705] dwmmc_rockchip ff500000.mmc: IDMAC supports 32-bit address mode.
[    2.446006] mmcblk1boot0: mmc1:0001 A3A551 4.00 MiB
[    2.446278] rk3328-dmc ff780000.dmc: current ATF version 0x101
[    2.446430] dwmmc_rockchip ff500000.mmc: Using internal DMA controller.
[    2.448004] dwmmc_rockchip ff500000.mmc: Version ID is 270a
[    2.448630] dwmmc_rockchip ff500000.mmc: DW MMC controller at irq 46,32 bit host data width,256 deep fifo
[    2.451842] mmcblk1boot1: mmc1:0001 A3A551 4.00 MiB
[    2.454295] of_cfs_init
[    2.454635] of_cfs_init: OK
[    2.456383] mmcblk1rpmb: mmc1:0001 A3A551 16.0 MiB, chardev (241:0)
[    2.463824] mmc_host mmc0: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ div = 0)
[    2.480752] Freeing unused kernel memory: 4352K
[    2.481451] Run /init as init process
[    3.336139] gpio-syscon ff100000.syscon:gpio: can't read the data register offset!
[    3.432966] rockchip-u3phy ff470000.usb3-phy: vbus_drv is not assigned
[    3.443864] rockchip-u3phy ff470000.usb3-phy: Rockchip u3phy initialized successfully
[    3.457373] rockchip-drm display-subsystem: [drm] Cannot find any crtc or sizes
[    3.503830] random: crng init done
[    3.552479] rk_gmac-dwmac ff550000.ethernet: IRQ eth_wake_irq not found
[    3.553430] rk_gmac-dwmac ff550000.ethernet: IRQ eth_lpi not found
[    3.554333] rk_gmac-dwmac ff550000.ethernet: PTP uses main clock
[    3.555379] rk_gmac-dwmac ff550000.ethernet: clock input or output? (output).
[    3.556182] rk_gmac-dwmac ff550000.ethernet: Can not read property: tx_delay.
[    3.556970] rk_gmac-dwmac ff550000.ethernet: set tx_delay to 0x30
[    3.557708] rk_gmac-dwmac ff550000.ethernet: Can not read property: rx_delay.
[    3.558486] rk_gmac-dwmac ff550000.ethernet: set rx_delay to 0x10
[    3.559208] rk_gmac-dwmac ff550000.ethernet: integrated PHY? (yes).
[    3.560060] rk_gmac-dwmac ff550000.ethernet: cannot get clock clk_mac_refout
[    3.560861] rk_gmac-dwmac ff550000.ethernet: cannot get clock clk_mac_speed
[    3.566814] rk_gmac-dwmac ff550000.ethernet: init for RMII
[    3.605801] rk_gmac-dwmac ff550000.ethernet: User ID: 0x10, Synopsys ID: 0x35
[    3.606525] rk_gmac-dwmac ff550000.ethernet:         DWMAC1000
[    3.607042] rk_gmac-dwmac ff550000.ethernet: DMA HW capability register supported
[    3.607763] rk_gmac-dwmac ff550000.ethernet: RX Checksum Offload Engine supported
[    3.608468] rk_gmac-dwmac ff550000.ethernet: COE Type 2
[    3.608987] rk_gmac-dwmac ff550000.ethernet: TX Checksum insertion supported
[    3.609829] rk_gmac-dwmac ff550000.ethernet: Wake-Up On Lan supported
[    3.610683] rk_gmac-dwmac ff550000.ethernet: Normal descriptors
[    3.611284] rk_gmac-dwmac ff550000.ethernet: Ring mode enabled
[    3.611863] rk_gmac-dwmac ff550000.ethernet: Enable RX Mitigation via HW Watchdog Timer
[    4.090545] EXT4-fs (mmcblk1p2): mounted filesystem with writeback data mode. Opts: data=writeback. Quota mode: none.
[    4.587396] systemd[1]: System time before build time, advancing clock.
[    4.610852] systemd[1]: Inserted module 'autofs4'
[    4.682223] systemd[1]: systemd 241 running in system mode. (+PAM +AUDIT +SELINUX +IMA +APPARMOR +SMACK +SYSVINIT +UTMP +LIBCRYPTSETUP +GCRYPT +GNUTLS +ACL +XZ +LZ4 +SECCOMP +BLKID +ELFUTILS +KMOD -IDN2 +IDN -PCRE2 default-hierarchy=hybrid)
[    4.685351] systemd[1]: Detected architecture arm64.
[    4.727267] systemd[1]: Set hostname to <mkspi>.
[    4.887696] dw-apb-uart ff130000.serial: forbid DMA for kernel console
[    5.146287] systemd[1]: Configuration file /usr/lib/systemd/system/systemd-journald.service.d/override.conf is marked executable. Please remove executable permission bits. Proceeding anyway.
[    5.149036] systemd[1]: Configuration file /lib/systemd/system/armbian-ramlog.service is marked executable. Please remove executable permission bits. Proceeding anyway.
[    5.155355] systemd[1]: Configuration file /lib/systemd/system/armbian-zram-config.service is marked executable. Please remove executable permission bits. Proceeding anyway.
[    5.211649] systemd[1]: Configuration file /lib/systemd/system/armbian-hardware-optimize.service is marked executable. Please remove executable permission bits. Proceeding anyway.
[    5.215754] systemd[1]: Configuration file /lib/systemd/system/armbian-hardware-monitor.service is marked executable. Please remove executable permission bits. Proceeding anyway.
[    5.247944] systemd[1]: Configuration file /etc/systemd/system/logrotate.service is marked executable. Please remove executable permission bits. Proceeding anyway.
[    5.307420] systemd[1]: Configuration file /lib/systemd/system/bootsplash-hide-when-booted.service is marked executable. Please remove executable permission bits. Proceeding anyway.
[    5.891972] EXT4-fs (mmcblk1p2): re-mounted. Opts: commit=1,errors=remount-ro. Quota mode: none.

Armbian 22.05.0-trunk Buster ttyS2

mkspi login: [   54.434512] Disabling IRQ #59
```

