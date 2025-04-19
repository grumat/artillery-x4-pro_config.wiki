This article show how to update your Linux installation of the Artillery SideWinder X4 Pro/Plus (including S1).


# Introduction

As mentioned in other articles, a Klipper printer is based on a Linux installation. In fact, the Linux distribution behind your printer is called **Armbian**, which is an adaptation of the traditional **Debian Linux** but targeted for portable ARM devices.

In general if you read the documentation for the Armbian Linux, most of the described features and resources are valid here.


# Updating the Linux Installation

Becaus nowadays vulnerabilities are constantly explored by hackers, we receive constant patches for our operating systems. If you are behind a firewall (your home router has one) you are probably on the safe side and you will not have to care much.

> Look, when hackers want to invade a bank, NASA or the US Army they do not perform this directly from their machines. The look for open machines around the world and build a almost endless chain of accesses to perform an attack. An open system can be simply linked on that chain an used to make tracking of an attack almost impossible.  
This is valid for your computer, mobile and even your rooter.

So the following steps we will use the classic `apt` tool to update your Linux installation.

## Login using SSH

Log into your printer using the SSH link. Please follow the [SSH Access](SSH-Access) article for instructions to do so.

## Enable Super User

After you log in you receive the greetings of your OS:
```sh
Password:
 _ __ ___ | | _____ _ __ (_)
| '_ ` _ \| |/ / __| '_ \| |
| | | | | |   <\__ \ |_) | |
|_| |_| |_|_|\_\___/ .__/|_|

Welcome to Armbian 22.05.0-trunk  with bleeding edge chip64

m load:   26%           lt from Up time:       1 min
Memory usage:  21% of 976M      IP:            169.216.223 192.168.0.171
CPU temp:      45°C     f /:    21% of 29G

[ 0 security updates available, 1 updates total:
                                                 Last check: 2025-04-19 15:14

```

Here you should type the following:

```sh
mks@mkspi:~$ sudo -i
[sudo] password for mks:
```

Usually you have to repeat your password to enable the root account.

## Updating the APT Catalog

First we have to update the APT package catalog. You need to type the following:

```sh
root@mkspi:~# apt-get update
```

This will create an output abbreviated here:

```sh
Get:2 http.org buster/updates InRelease [34.8 kB]   22 kB 0%] [Waiting for headers]
Get:3 http://deb.debian.org/debian buster-updates InRelease.6 kB]se 122 kB/122 kB 100%]
Ign:4 http://deb.debian.org/debian buster-backports InRelease
Err:5 http://deb.debian.org/debian buster-backports Release
  404  Not Found [IP:
Get:6 http://security.debian.org buster/updates/contrib armhf Packages [3,696 B]
Get:7 http://security.debian.org bustes [782 kB]r headers]
Get:8 http://security.debian.org bues/non-free armhf Packages [11.3 kB]
Get:9 http://security.debian.org buPackages [6,166 B]
                                               /security.debian.org buster/updates/main armhf Packages [785 kB]
Get:11 http://security.debian.org ges [3,727 B]          5%]
Get:12 http://deb.debian.org/debian e arm64 Packages [64.2 kB]
...
...
...
Get:19 http://deb.debian.org/debian buster-updates/main armhf Packages 8-18-2019.35.pdiff [283 B]
Reading package lists... Done                                                0s
E: The repository 'http://deb.debian.org/debian buster-backports Release' no longer has a Releas repository can't be done securely, and is therefore disabled by default.
N: See apt-secure(8) reation and user configuration details.
N: Repository 'http://sy.debian.org buster/updates InRelease' changed its 'Suite' value from 'oldstable' to 'oldoldstable'
N: Repository 'http://deb.dorg/debian buster InRelease' changed its 'Version' value from '10.12' to '10.13'
N: Repository 'http://deb.debian.org/debian bu InRelease' changed its 'Suite' value from 'oldstable' to 'oldolepository 'http://deb.debian.org/debian buster-updates InRelease' changed its 'Suite' value fromo 'oldoldstable-updates'
```

## Upgrading all the Packages

Finally after the package catalog is up to date we can upgrade all packages, by typing:

```sh
root@mkspi:~# apt-get upgrade
```

This will display something similar to:

```
Reading package lists... Done
Building dependency tree
Reading state information... Done
Calculating upgrade... Done
The following packages will be upgraded:
  avahi-autoipd base-files bind9-host bluez bluez-cups bluez-obexd bsdutils
  bzip2 cpio cups cups-bsd cups-client cuups-daemon cups-filters cups-filters-core-drivers cups-ipp-utils cups-ppdc
  cups-server-commonbian-archive-keyring
  distro-info-data dnsutils fdisk ffmpeg f-opensymbol ghostscript
  ghostscript-x git git-man gnome-orca gstreamer1.0-plugins-base
  ...
  ...
  ...
  openssh-server openssh-sftp-serverpoppler-utils python2.7
  python2.7-dev python2.7-minimal python3-distro-info python3-idna
  ppython3-reportlab python3-reportlab-accel
  python3-requests pyurllib3 python3.7 python3.7-dev python3.7-minimal
  rfkill samba-common samba-libs smbclient sqlite3 sudo sysstat systemd
  syd-sysv tar tmux tzdata udev udisks2 unzip util-linux uuid-dev vin vim-runtime wireguard-tools wireless-regdb wpasupplicant
  xserver-common xserver-xorg-core xlib1g zlib1g-dev
258 upgraded, 0 newly installed, 0 to remove and 0 not upgraded.188 MB of archives.
After this operation, 626 kB of additional disk space will be used.
Do you want to upgrade [Y/N]
```

Type the [**Y**] key to start the upgrade. This will download all packages and install them:

```
Get:1 http://deb.debian.org/debian buster/main arm[69.9 kB]
Get:3 http://deb.debian.org/2.9.1-3+deb10u3 [526 kB]                arm64 1:2.33.1-0.1+deb10u1 [119 kB]
Get:4 http://security.debian.org buster/updates/main 4 6.1+20181013-2+deb10u5 [403 kB]
Get:5 httebian.org buster/updates/main arm64 tar arm64 1.30+dfsg-6+deb10u1 [767 kB]
...
Get:254 http://securiates/main arm64 tmux arm64 2.8-3+deb10u1 [283 kB]
G.debian.org buster/updates/main arm64 udisks2 arm64 2.8.1-4+deb156 kB]
Extracting templates from packages: 100%
Preconfiguring packages ...
setting xserver-xorg-legacy/xwrapper/allowed_users from configuration file
(Reading database ... 147663 files and directories currently installed.)
Preparing to unpack .../base-files_10.3+deb10u13_arm64.deb ...
Unpacking base-files (10.3+deb10u13) over (10.3+deb10u12) ...
Setting up base-files (10.3+deb10u13) ...
...
Setting up libksba8:arm64 (1.3.5-2+deb10u2) ...
Setting up libgs9-common (9.27~dfsg-2+deb10u9) ...
Setting up libexpat1:arm64 (2.2.6-2+deb10u7) ...
Setting up cpio (2.12+dfsg-9+deb10u1) ...
...
Setting up cups (2.2.10-6+deb10u10) ...
Updating PPD files for cups ...
Updating PPD files for cups-filters ...
Updating PPD files for foomatic-db-compressed-ppds ...
Updating PPD files for openprinting-ppds ...
Updating PPD files for hpcups ...
Setting up cups-bsd (2.2.10-6+deb10u10) ...
...
Processing triggers for cracklib-runtime (2.9.6-2) ...
Processing triggers for libgdk-pixbuf2.0-0:arm64 (2.38.1+dfsg-1)
Processing triggers for ntp (1:4.2.8p12+dfsg-4) ...
Processing triggers for fontconfig (2.13.1-2) ...
```

Wow! That were 258 packages!!!

## Reboot your printer

After so many packages it is pretty obvious that a restart is recommended. So type:

```sh
root@mkspi:~# reboot
Terminated
```

The terminal breaks this time because connection is lost.

### Important Recommendation

Reboot your printer using the `reboot` on your terminal. After writing so many packages into the eMMC do not turn your printer off simply by switching the power supply. Turning it simply off is the same as a system crash! Data stored in temporary buffers may have not been written properly. Although Linux implements a feature called *Journaling*, to help address the issue of a system crash, it is better to stay on the safe side.

Commanding a `reboot` like shown above will allow all the buffers to be gently flushed and cleared.

-- TODO 

```
root@mkspi:~# [  709.257649] watchdog: watchdog0: watchdog did not stop!
[  709.815216] reboot: Restarting system
INFO:    PSCI Power Domain Map:
INFO:      Domain Node : Level 2, parent_node -1, Staode : Level 1, parent_node 0, State ON (0x0)
INFO:      Domain Node : Level 0, parent_node 0, SNFO:      Domain Node : Level 0, parent_node 0, State ON (0x0)
FO:      CPU Node : MPID 0x0, parent_node 1, State ON (0x0)
INFO:      CPU Node : MPID 0x1, parent_node 1, State ON (0x0)
INFO:      CPU Node : MPID 0x2, parent_node 1, State ON (0x0)
INFO:      CPU Node : MPID 0x3, parent_node 1, State ON (0x0)
DDR version 1.16 20190528
ID:0x805 N
In
SRX
DDR3
333MHz
Bus Width=32 Col=10 Bank=8 Row=15 CS=Die Bus-Width=16 Size=1024MB
ddrconfig:1
OUT
Boot1 Release Time: May 13 2019 17:34:36, version: 2.50
ChipTypmmc2:cmd19,100
SdmmcInit=2 0
BootCapSize=2000
UserCapSize=29600MB
FwPartOffset=2000 , 2000
SdmmcInit=0 NOT PRESENT
StorageInit ok = 10760
Raw SecureMode eInit read PBA: 0x4
SecureInit read PBA: 0x404
SecureInit read PBA: 0x804
SecureInit read PBA: 0xc04
SecureInit read PBA: 0x1004
SecureInit ret = 0, SecureMode = 0
atags_set_bootdev: ret:(0)
GPT 0x337a9f0 signature is
recovery gpt...
GPT 0x337a9f0 signature is wrong
recovery gpil!
LoadTrust Addr:0x4000
No find bl30.bin
No find bl32.bin
Load uboot, ReadLba = 2000
Load OK, addr=0x200000, size=0xae7a8
RunBL31 0x40000
INFO:    Preloader serial: 2
NOTICE:  BL31: v1.3(debug):403e0b816
NOTICE:  BL31: Built : 14:13:08, Aug 11 2020
NOTICE:  BL31:Rockchip release version: v1.3initialized
INFO:    Using opteed sec cpu_context!
INFO:    boot cpu mask: 1
INFO:    plat_rockchip_pmu_init: pd status 0xe
INFO:    BL31: Initializing runtime services
WARNING: No OPTEE provided by BL2 boot loader, Booting device without OPTEE initialization. SMC`s destined for OPTEE will return SMC_UNK
ERROR:  g runtime service opteed_fast
INFO:    BL31: Preparing for EL3 it to normal world
INFO:    Entry point address = 0x200000
INFSR = 0x3c9


U-Boot 2021.07-armbian (Jul 25 2022 - 01:50:32 +0000)

Model: Makerbase mkspi
DRAM:  1022 MiB
PMIC:  RK8050 (on=0x40, off=0x00)
MMC:   mmc@ff500000: 1, mmc@ff520000: 0
Loading Environment from MMC... Card did not respond to voltage select! : -110
*** Warning - No block device, using default env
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
Retrieving file: /extlinux/extlin334 bytes read in 4 ms (81.1 KiB/s)
1:      Armbian
Retrieving file: /uInitrd
12587616 bytes read in 283 ms (42.4 MiB/s)
Retrieving file: /Image
30327296 bytes read in 676 ms (42.8 MiB/s)
append: root=UUID=5dcae443-0796-4029-ae6c-bf5bd2a37067 console=uart8250,mmio32,0xff130000 console=tty0 rootflags=data=writeback rw no_console_suspenepair=yes net.ifnames=0 bootsplash.bootfile=bootsplash.armbian
Retrieving file: /dtb/rockchip/r65355 bytes read in 7 ms (8.9 MiB/s)
Moving Image from 0x2080000 to 0x2200000, end=3f90000
## Loading init Ramdisk from Legacy Image at 06000000 ...
   Imnitrd
   Image Type:   AArch64 Linux RAMDisk Image (gzip compreta Size:    12587552 Bytes = 12 MiB
   Load Address: 00000000
   Entry Point:  00000000
   VeOK
## Flattened Device Tree blob at 01f00000
   Booting using the blob at 0x1f00000
   Loading Ramdisk to 3d329000, end 3df2a220 ... OK
   Loading Device Tree to 000000003d316000, end 000000003d328f4a ... OK

Starting kernel ...

[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x410fd034]
[    0.000000] Linux veron 5.16.20-rockchip64 (root@kenneth) (aarch64-linux-gnu-gcc (GNUhain for the A-profile Architecture 8.3-2019.03 (arm-rel-8.36)) 8.3.0, GNU ld (GNU Toolchain for the A-profile Architecture 8.3-2019.03 (arm-rel-8.36)) 2.32.0.2unk SMP PREEMPT Mon Jul 25 01:58:45 UTC 2022
[    0.000000] Machine model: Makerbase mks-pi
[    0.000000] earlycon: uart8250 at MMIO32 0x00000000ff130000 (op 0.000000] printk: bootconsole [uart8250] enabled
[    0.000000] efi: UEFI not found.
[    0.000000] NUMA: No NUMA configuration found
[    0.000000] NUMA: Faking a node at [mem 0x0000000000200000-0x000000003fffffUMA: NODE_DATA [mem 0x3fdb1040-0x3fdb2fff]
[    0.000000] Zone ranges:
[    0.000000]   DMA   200000-0x000000003fffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone start for each node
[    0.000000] Eanges
[    0.000000]   node   0: [mem 0x0000000000200000-0x00000fffffff]
[    0.000000] Initmem setup node 0 [mem 0x0000000000200000-0x000000003fffffff]
[    0.000000] On node 0, zone DMA: 512 pages in unavailable ranges
[    0.000000] cma: Reserve 0x0000000035000000
[    0.000000] psci: probing for conduit method from DT.
[    0.000000] ps.0 detected in firmware.
[    0.000000] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: MIGRATE_INFO_TYPE not supported.
[    0.000000] psciConvention v1.0
[    0.000000] percpu: Embedded 29 pages/cpu s80856 r8192 d29736 u118784
[    0.000000] Detected VIPT I-cache    0.000000] CPU features: detected: ARM erratum 845719
[    0.000000] Fallback order for Node 0: 0
[    0.000000] Built 1 zos, mobility grouping on.  Total pages: 257544
[    0.000000] Policy zone: DMA
[    0.000000] Kernel command line: root=UUID=5dcae443-0796-4029-ae6c-bf5bd2a370,0xff130000 console=tty0 rootflags=data=writeback rw no_console_suspend consoleblank=0 fsck.fix=air=yes net.ifnames=0 bootsplash.bootfile=bootsplash.armbian
[    0.000000] Dentry cache hash table entries: 131072 (order: 8,  linear)
[    0.000000] Inode-cache hash table entries: 65536 (4288 bytes, linear)
[    0.000000] mem auto-init: stack:off, heap alloc:on, heap free:off
[    0.000000] Memory: 852060K/1046528K available (15936K kernel code, 2672K rwdata, 6548K rodat init, 592K bss, 63396K reserved, 131072K cma-reserved)
[    0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes[    0.000000] trace event string verifier disabled
[    0.000000] rcu: Preemptible hierarchicaU implementation.
[    0.000000] rcu:     RCU event tracing is enabled.
[    0.000000] rcu:     RCU restricting CPUs from NR_CPUS=256 to nr_cpu_ids=4.
[    0.00000Tasks RCU enabled.
[    0.000000]  Rude variant of Tasks RCU enabled.
[    0.000000]  Tracing of Tasks RCU enabled.
[    0.000000] rcu: RCU calculated value of scheduler-enlistment delay is 25 jiffies.
[    0.000000] rcu: Adjusting geometry for rcu_fans=4
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] Root IRQ handler: gic_handle_irq
[    0.000000] plit EOI/Deactivate mode
[    0.000000] random: get_random_bytes called from start_kernelx808/0x9ec with crng_init=0
[    0.000000] arch_timer: cp15 timer(s) running at 24.00MHz (phys)0] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycx588fe9dc0, max_idle_ns: 440795202592 ns
[    0.000001] sched_clock: 56 bits at 24MHz, resolution 41ns, wraps every 4398046511097ns
[    0.002212] Console: colour dummy device 80x25
[    0.002637] printk: console [tty0] enabled029] printk: bootconsole [uart8250] disabled
[    0.000000] Booting Linux on physical CPU 0x0000000000 [0x410fd034]
[    0.000000] Linux version 5.16.20-rockchip64 (root@kenneth) (aarch64-linux-gnu-gcc (Gor the A-profile Architecture 8.3-2019.03 (arm-rel-8.36)) 8.3.0, GNU ld (GNU Toolchain for the A8.3-2019.03 (arm-rel-8.36)) 2.32.0.20190321) #trunk SMP PREEMPT l 25 01:58:45 UTC 2022
[    0.000000] Machine model: Makerbase mks-pi
[    0.000000] earlycon: uart8250 at MMIO32 0x00000000ff130000 (options '')
[    0.000000] printk: bootconsole [uart8250] enabled
[    0.000000] efi: UEFI not found.
[    0.000000] NUMA: No NUMA configuration found
[    0.000000] NUMA: Faking amem 0x0000000000200000-0x000000003fffffff]
[    0.000000] NUMA: NODE_DATA [mem 0x3fdb1040-0x3fd[    0.000000] Zone ranges:
[    0.000000]   DMA      [mem 0x000000200000-0x000000003fffffff]
[    0.000000]   DMA32    empty
[    0.000000]   Normal   empty
[    0.000000] Movable zone stt for each node
[    0.000000] Early memory node ranges
[    0 node   0: [mem 0x0000000000200000-0x000000003fffffff]
[    0.000000] Initmem setup node 0 [mem000000003fffffff]
[    0.000000] On node 0, zone DMA: 512 pagesn unavailable ranges
[    0.000000] cma: Reserved 128 MiB at 0x0000000035000000
[    0.000000] psci: probing for conduit methofrom DT.
[    0.000000] psci: PSCIv1.0 detected in firmware.
[] psci: Using standard PSCI v0.2 function IDs
[    0.000000] psci: MIGRATE_INFO_TYPE not suppor psci: SMC Calling Convention v1.0
[    0.000000] percpu: Embed29 pages/cpu s80856 r8192 d29736 u118784
[    0.000000] Detected VIPT I-cache on CPU0
[    0.000000] CPU features: detected: ARM erratum 845719
000] Built 1 zonelists, mobility grouping on.  Total pages: 257544
[    0.000000] Policy zone: ernel command line: root=UUID=5dcae443-0796-4029-ae6c-bf5bd2a370sole=uart8250,mmio32,0xff130000 console=tty0 rootflags=data=writeback rw no_console_suspend consoleblank=0 fsck.fix=yes fsck.reps net.ifnames=0 bootsplash.bootfile=bootsplash.armbian
[    0.0y cache hash table entries: 131072 (order: 8, 1048576 bytes, linear)
[    0.000000] Inode-caches: 65536 (order: 7, 524288 bytes, linear)
[    0.000000] mem aut: stack:off, heap alloc:on, heap free:off
[    0.000000] Memory: 852060K/1046528K available (15936K kernel code, 2672K rwdata,8K rodata, 4352K init, 592K bss, 63396K reserved, 131072K cma-re   0.000000] SLUB: HWalign=64, Order=0-3, MinObjects=0, CPUs=4, Nodes=1
[    0.000000] trace evsabled
[    0.000000] rcu: Preemptible hierarchical RCU implemeation.
[    0.000000] rcu:     RCU event tracing is enabled.
[    0.000000] rcu:     RCU restricting CPUs from NR_CPUS=256 to nr_cpu=4.
[    0.000000]  Trampoline variant of Tasks RCU enabled.
[00]    Rude variant of Tasks RCU enabled.
[    0.000000]  Tracing variant of Tasks RCU enabled.
RCU calculated value of scheduler-enlistment delay is 25 jiffies 0.000000] rcu: Adjusting geometry for rcu_fanout_leaf=16, nr_cpu_ids=4
[    0.000000] NR_IRQS: 64, nr_irqs: 64, preallocated irqs: 0
[    0.000000] Root IRQ handler: gic_handle_irq
[    0. Using split EOI/Deactivate mode
[    0.000000] random: get_random_bytes called from start_kernng_init=0
[    0.000000] arch_timer: cp15 timer(s) running at 2MHz (phys).
[    0.000000] clocksource: arch_sys_counter: mask: 0xffffffffffffff max_cycles: 0x588fe9dc0, max_idle_ns: 44079520 ns
[    0.000001] sched_clock: 56 bits at 24MHz, resolution 41ery 4398046511097ns
[    0.002212] Console: colour dummy device 80x25
[    0.002637] printk: cabled
[    0.003029] printk: bootconsole [uart8250] disabled
[0.003646] Calibrating delay loop (skipped), value calculated using timer frequency.. 48.00 BogoMIPS (lpj=96000)
[    0.003695] max: default: 32768 minimum: 301
[    0.003867] LSM: Security Ftializing
[    0.003946] Yama: becoming mindful.
[    0.004123] AppArmor: AppArmor initializednt-cache hash table entries: 2048 (order: 2, 16384 bytes, linear[    0.004361] Mountpoint-cache hash table entries: 2048 (order: 2, 16384 bytes, linear)
[    0.008304] rcu: Hierarchical SRCU plementation.
[    0.011580] EFI services will not be available12368] smp: Bringing up secondary CPUs ...
[    0.013590] Detected VIPT I-cache on CPU1
[    0d secondary processor 0x0000000001 [0x410fd034]
[    0.015104] ed VIPT I-cache on CPU2
[    0.015208] CPU2: Booted secondary processor 0x0000000002 [0x410fd034]
[    0.016630] Detected VIPT I-cache on CPU3
[    0.016737] CPU3: Booted secondary processo03 [0x410fd034]
[    0.016964] smp: Brought up 1 node, 4 CPUs
[    0.017091] SMP: Total of 4 p
[    0.017116] CPU features: detected: 32-bit EL0 Support
[  017137] CPU features: detected: 32-bit EL1 Support
[    0.017168] CPU features: detected: CRC32 instructions
[    0.037770] CP All CPU(s) started at EL2
[    0.037915] alternatives: patchin
                                    [    0.040443] devtmpfs: initialized
 Registered setend emulation handlerer emulation handler
[    0.063224] clocksourceies: mask: 0xffffffff max_cycles: 0xffffffff, max_idle_ns: 7645041785100000 ns
[    0.063313] futex hash table entries: 1024 (o: 4, 65536 bytes, linear)
[    0.070151] pinctrl core: initialisubsystem
[    0.071455] DMI not present or invalid.
[    0.072521] NET: Registered PF_NETLINKamily
[    0.077871] DMA: preallocated 2048 KiB GFP_KERNEL pool for atomic allocations
[    0.079515] DMA: preallocated 2048 KiB GFP_KERNEL|GFP_DMA pool for atomic allocations
[    0.082809A: preallocated 2048 KiB GFP_KERNEL|GFP_DMA32 pool for atomic al[    0.083079] audit: initializing netlink subsys (disabled)
[    0.083622] audit: type=2000 auitialized audit_enabled=0 res=1
[    0.085308] thermal_sys: Regred thermal governor 'fair_share'
[    0.085327] thermal_sys: Registered thermal governor 'bang_bang'
[    0.085364] thermal_sys: Registered thermal governor 'step_wise'
[    0.085390] theristered thermal governor 'user_space'
[    0.085990] cpuidle: using governor menu
[    0.08650und 6 breakpoint and 4 watchpoint registers.
[    0.086755] ASIcator initialised with 65536 entries
[    0.088737] Serial: AMBA PL011 UART driver
[    0.112824] platform ff3c0000.hdmi: Fixi up cyclic dependency with ff370000.vop
[    0.142193] rockchip00.gpio: probed /pinctrl/gpio@ff210000
[    0.143712] rockchip-gpio ff220000.gpio: probed /pinc
                                                        [    0.145072] rockchip-gpio ff230000.gpio: probed /pinctrl/gpi0000
[    0.146552] rockchip-gpio ff240000.gpio: probed /pinctrl/gpio@ff240000
[    0.175890] HugeTLB registered 1.00 GiB pageize, pre-allocated 0 pages
[    0.175952] HugeTLB registered 32size, pre-allocated 0 pages
[    0.175984] HugeTLB registered 2.00 MiB page size, pre-allocated012] HugeTLB registered 64.0 KiB page size, pre-allocated 0 page[    0.177416] cryptd: max_cpu_qlen set to 1000
[    0.244694] raid6: neonx8   gen()  1042 MB/s
[    0.312847] raid6: neonx8  ()   775 MB/s
[    0.380991] raid6: neonx4   gen()  1072 MB/s
131] raid6: neonx4   xor()   767 MB/s
[    0.517276] raid6: neonx2   gen()  1009 MB/s
[    0.5   xor()   707 MB/s
[    0.653573] raid6: neonx1   gen()   885 [    0.721739] raid6: neonx1   xor()   608 MB/s
[    0.789884] raid6: int64x8  gen()   745 MB/s
[    0.858084] raid6: int64x8  xor()   391 MB/s
[    0.926177] raid6: int64x4  gen()   830 MB.994333] raid6: int64x4  xor()   424 MB/s
[    1.062494] raid6: int64x2  gen()   708 MB/s
[   t64x2  xor()   375 MB/s
[    1.198795] raid6: int64x1  gen()   /s
[    1.266936] raid6: int64x1  xor()   274 MB/s
[    1.266964] raid6: using algorithm neonx4 gen() 1072 MB/s
[    1.266989raid6: .... xor() 767 MB/s, rmw enabled
[    1.267014] raid6: ucovery algorithm
[    1.270292] iommu: Default domain type: Translated
[    1.270344] iommu: nvalidation policy: strict mode
 1.274763] SCSI subsystem initialized
[    1.275674] usbcore: registered new interface driver usbfs
[    1.275789] usbcore: restered new interface driver hub
[    1.275880] usbcore: registece driver usb
[    1.276912] pps_core: LinuxPPS API ver. 1 registered
[    1.276944] pps_core: Copyright 2005-2007 Rodolfo Giometti <giometti@linux.it>
[    1.277001] PTP clock support registered
[    1.277393] EDAC MC: Ver: 3.0.0
[    1.279843] NetLabel: Initializing
[    1.279893NetLabel:  domain hash size = 128
[    1.279914] NetLabel:  proABELED CIPSOv4 CALIPSO
[    1.280070] NetLabel:  unlabeled traffic allowed by default
[    1.2Switched to clocksource arch_sys_counter
[    1.388680] VFS: Ditas dquot_6.6.0
[    1.388848] VFS: Dquot-cache hash table entries: 512 (order 0, 4096 bytes)
[    1.390616] AppArmor: AppArmor Filesystem Enabled
[    1.405756] NET: Registered PF_INET proly
[    1.406098] IP idents hash table entries: 16384 (order: 5, 131072 bytes, linear)
[    1.ortaddr_hash hash table entries: 512 (order: 1, 8192 bytes, line[    1.408186] TCP established hash table entries: 8192 (order: 4, 65536 bytes, linear)
[    1.408489] TCP bind hash table entr 8192 (order: 5, 131072 bytes, linear)
[    1.408724] TCP: Hashigured (established 8192 bind 8192)
[    1.409025] UDP hash table entries: 512 (order: 2, 16384[    1.409193] UDP-Lite hash table entries: 512 (order: 2, 16384, linear)
[    1.409615] NET: Registered PF_UNIX/PF_LOCAL protocol family
[    1.409694] NET: Registered PF_XDP protocol famil[    1.409734] PCI: CLS 0 bytes, default 64
[    1.410639] Tryi rootfs image as initramfs...
[    1.418538] hw perfevents: enabled with armv8_cortex_a53 PMU dailable
[    1.419572] kvm [1]: IPA Size Limit: 40 bits
[    1.422317] kvm [1]: vgic interrupt IRQ9
[    1.422715] kvm [1]: Hyp mode initialized successfully
[    1.426718] Initialise syst trusted keyrings
386] workingset: timestamp_bits=44 max_order=18 bucket_order=0
[    1.439518] zbud: loaded
[  : version 4.0 (2009/01/31) Phillip Lougher
[    1.444398] fuse:(API version 7.35)
[    1.447277] integrity: Platform Keyring initialized
[    1.520257] xor: measuring software checksum speed
[    1.528468]    8regs           :  1220 MB/sec
[    1.5356egs          :  1402 MB/sec
[    1.544974]    arm64_neon      :  1075 MB/sec
[    1.545030] xo2regs (1402 MB/sec)
[    1.545071] Key type asymmetric register[    1.545139] Asymmetric key parser 'x509' registered
[    1.545548] Block layer SCSI generic (bsg) driver version 0.4 loaded or 246)
[    1.546040] io scheduler mq-deadline registered
[  io scheduler kyber registered
[    1.546505] io scheduler bfq registered
[    1.573861] dma-pl-controller: Loaded driver for PL330 DMAC-241330
[    1.573937]-pl330 ff1f0000.dma-controller:   DBUFF-128x8bytes Num_Chans-8 Num_Peri-20 Num_Events-16
[    1.581409] Serial: 8250/16550 drive ports, IRQ sharing disabled
[    1.587607] ff110000.serial: ttff110000 (irq = 19, base_baud = 1500000) is a 16550A
[    1.589679] ff120000.serial: ttyS1 at M= 20, base_baud = 1500000) is a 16550A
[    1.591695] ff130000.rial: ttyS2 at MMIO 0xff130000 (irq = 21, base_baud = 1500000) is a 16550A
[    1.686250] printk: console [ttyS2] enabled
[    1.688694] Serial: AMBA driver
[    1.691479] rockchip-vop ff370000.vop: Adding to iommu group [    1.716853] loop: module loaded
[    1.725350] enter spi_setup
[    1.725656] spi_setup, spi->mller->max_speed_hz:50000000
[    1.726423] exit spi_setup, max_speed_hz:5000000
[    1.728253] enter spi_match_device
[    1.728612] spi_match_device:of_driver_match_device
[    1.729453] Enter spi_probe, dev->of_node:/spi@ff190000/spi_fo.730101] spi_probe, of_clk_set_defaults:0
[    1.730524] spi_probe, dev_pm_domain_attach:0
[    1.731345] spi_probe, sdrv->probe:0
[    1.731910] enter spi_setup
[    1.732184] spi_setup, 000, spi->controller->max_speed_hz:50000000
[    1.732944] exitetup, max_speed_hz:5000000
[    1.734759] enter spi_match_device
[    1.735113] spi_match_device:of_driver_match_device
[    1.735790] Enter spi_probe, dode:/spi@ff190000/spi_for_cs1@1
[    1.736422] spi_probe, of_clk_set_defaults:0
[    1.736848], dev_pm_domain_attach:0
[    1.737667] spi_probe, sdrv->probe:[    1.741256] tun: Universal TUN/TAP device driver, 1.6
[    1.743593] thunder_xcv, ver 1.0
[    1.744007] thunder_bgx, ver 1.0
[    1.744391] nicpf, ver 1.0
[    1.746162] e1000e: Intel(R) PRO/1000 Network Driver
[    1.746657] e1000e: Copyright(c) 199on.
[    1.747326] igb: Intel(R) Gigabit Ethernet Network Driveght (c) 2007-2014 Intel Corporation.
[    1.748414] igbvf: Intel(R) Gigabit Virtual Function Ne.748987] igbvf: Copyright (c) 2009 - 2012 Intel Corporation.
[    1.750076] sky2: driver versio[    1.751593] VFIO - User Level0.3
[    1.756146] dwc2 ff580000.usb: supply vusb_d not found, using dummy regulator
[    1.757204] dwc2 ff580000.usb: supply vusb_a not found, using dummy regulator
[    1.771071] dwc2 ff580000.usb: DWC OTG Controller
[    1.771580] dwc2 ff580000.usb: new USB umber 1
[    1.772288] dwc2 ff580000.usb: irq 50, io mem 0xff580000
[    1.773342] usb usb1: New USB device found, idVendor=1dice= 5.16
[    1.774140] usb usb1: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    1.774807] usb usb1: Product: DWC OTG Controller
[    1.775244] usb usb1: Manufacturer: Linux 5.16.20-rockchip64 dwc2_hsotg
[    1.775852] usb usb1: SerialN ff580000.usb
[    1.777568] hub 1-0:1.0: USB [    1.778017] hub 1-0:1.0: 1 port detected
[    1.780576] ehci_hcd: USB 2.0 'Enhanced' Host Controller (EHCI) Driver
[    1.781279] ehci-pci: EHCI PCI platform driver
[    1.781844] ehci-platform: EHCIeneric platform driver
[    1.785233] ehci-platform ff5c0000.usb: EHCI Host Controller
[    1.785852] ehci-platform ff5c0000.usb: new USB bus registered, assigned bus number 2
[    1.801229] ehci-platform ff5c0000.usb: USB 2.0 started, EHCI 1.00
[    1.802468] usb usb2: New USB device found, idVendor=1vice= 5.16
[    1.803264] usb usb2: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[] usb usb2: Product: EHCI Host Controller
[    1.804384] usb us: Manufacturer: Linux 5.16.20-rockchip64 ehci_hcd
[    1.804973] usb usb2: SerialNumber: ff5c0000.usb
[    1.806594] hub 2-0:1.0: USB hub found
[    1.807084] hub 2-0:1.0: 1 port detected
[    1.808368] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) D   1.809004] ohci-pci: OHCI PCI platform driver
[    1.809619] ohci-platform: OHCI generic plat[    1.811010] ohci-platform ff5d0000.usb: Generic Platform OHCItroller
[    1.811674] ohci-platform ff5d0000.usb: new USB bus registered, assigned bus number 3
[    1.812641] ohci-platform ff5d0000.usb: irq 52, io mem 0xfd0000
[    1.877606] usb usb3: New USB device found, idVendor=1d6b, idProduct=0001, bcdDevice= 5.16
[    1.878413] usb usb3: New USB device strings: Mfr=3, Product=2.879077] usb usb3: Product: Generic Platform OHCI controller
[    1.879622] usb usb3: Manufactu-rockchip64 ohci_hcd
[    1.880211] usb usb3: SerialNumber: ff5000.usb
[    1.881837] hub 3-0:1.0: USB hub found
[    1.882322] hub 3-0:1.0: 1 port detected
[    1.884812] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.885463] xhci-hcd xhci-hcd.0.auto: new USB bus registered, 4
[    1.886493] xhci-hcd xhci-hcd.0.auto: hcc params 0x0220fe6version 0x110 quirks 0x0000000002010010
[    1.887487] xhci-hcd xhci-hcd.0.auto: irq 53, io mem[    1.888863] usb usb4: New USB device found, idVendor=1d6b, idProduct=0002, bcdDevice= 5.16
[    1.889985] usb usb4: New USB device strings: Mfr=3, Product=2alNumber=1
[    1.890676] usb usb4: Product: xHCI Host Controller
[    1.891130] usb usb4: Manufacturer: Linux 5.16.20-rockchip64 xhci-hcd
[    1.891721] usb usb4: SerialNumber: xhci-hcd.0.
[    1.893403] hub 4-0:1.0: USB hub found
[    1.893898] hub 4-0:1.0: 1 port detected
[    1.894960] xhci-hcd xhci-hcd.0.auto: xHCI Host Controller
[    1.895515] xhci-hcd xhci-hcd.0.auto: assigned bus number 5
[    1.896247] xhci-hcd xhci-hcd.0.auto: Host supports USB 3.0 SuperSpeed
[    1.897045] usb usb5: We don't know the algorithms for LPM r this host, disabling LPM.
[    1.898135] usb usb5: New USB dendor=1d6b, idProduct=0003, bcdDevice= 5.16
[    1.898914] usb usb5: New USB device strings: Mfr=3, Product=2, SerialNumber=1
[    1.899579] usb usb5: Product: xHCI Host Controller
[    1.900032] usb usb5: Manufacturer: Lihcd
[    1.900621] usb usb5: SerialNumber: xhci-hcd.0.auto
[    1.902304] hub 5-0:1.0: USB hub found
[    1.902751] hub 5-0:1.0: 1 port detected
[    1.904242] usbcore: registered new interface driver usb-storage
[    1.908431] mousedev: PS/2 mouse device common for all mice
[    1.909875] SPI driver ads7846 has no spi_device_id for ti,tsc2046
[    1.910477] SPI driver ads7846 has no spi_device_id fo3] SPI driver ads7846 has no spi_device_id for ti,ads7845
[    1.911603] SPI driver ads7846 hasfor ti,ads7873
[    1.912212] enter spi_match_device
[    1.912551] of_driver_match_device fai.912927] dev_node:/spi@ff190000/spi_for_cs0@0, drv_name:ti,tsc20[    1.913596] enter spi_match_d2] of_driver_match_device failed
[    1.914299] dev_node:/spi@ff190000/spi_for_cs1@1, drv_name:ti,tsc2046
[    1.916334] i2c_dev: i2c /dev entries driver
[    1.923079] rk808 1-0018: chip id: 0x8050
[    1.933548] rk808-regulator rk808-regulator: there is no dvs0[    1.934202] rk808-regulator ror: there is no dvs1 gpio
[    1.934782] rk808-regulator rk808-regulator: max buck steps per change: 8
[    1.958076] random: fast init done
[    2.008114] rk808-rtc rk808-rtc: registered as rtc0
[    2.011675] rk808-rtc rk808-rtc: setting system clock to 2016-01-21T09:01:08 UTC (1453366868)[    2.016145] input: rk805 pwrkey as /devices/platform/ff160000.i2c/i2c-1/1-0018/rk805-pwrkey/i[    2.023929] dw_wdt ff1a0000.watchdog: No valid TOPs array spe[    2.029874] sdhci: Secure Digital Host Controller Interface d[    2.030565] sdhci: Copyright( 2.031005] Synopsys Designware Multimedia Card Interface Driver
[    2.035365] dwmmc_rockchip ff510000.mmc: IDMAC supports 32-bi
                                                                [    2.035673] dwmmc_rockchip ff520000.mmc: IDMAC supports 32-bit address mode.
[    2.036103] dwmmc_rockchip ff510000.mmc: Using internal DMA controller.
[    2.036736] dwmmc_rockchip ff520000.mmc: Using internal DMA conockchip ff510000.mmc: Version ID is 270a
[    2.037962] dwmmc_rockchip ff520000.mmc: Version ID 2.038616] dwmmc_rockchip ff510000.mmc: DW MMC controller at irqit host data width,256 deep fifo
[    2.039063] dwmmc_rockchip ff520000.mmc: DW MMC controller at irq 48,32 bit host data width,256 deep fifo
[    2.040446] dwmmc_rockchip ff510000.mmc: alloc-pwrseq
[    2.041313] mmc_host mmc2: card is non-removable.
[    2.043509] ledtrig-cpu: registered to indicate activity on C 2.044048] mmc_host mmc1: card is non-removable.
[    2.046693] hid: raw HID events driver (C) Jiri Kosina
[    2.047516] usbcore: registered ned
[    2.048061] usbhid: USB HID core driver
[    2.054748] mmc_host mmc2: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ v = 0)
[    2.055792] drop_monitor: Initializing network drop monitor service
[    2.057801] NET: Registered PF_INET6 protocol family
[    2.062240] mmc_host mmc1: Bus speed (slot 0) = 400000Hz (slo[    2.077224] usb 1-1: new full-speed USB device number 2 using[    2.176355] mmc_host mmc1: Bus speed (slot 0) = 150000000Hz (50000000HZ div = 0)
[    2.199689] mmc_host mmc2: Bus speed (slot 0) = 50000000Hz (slot req 50000000Hz, actual 50000v = 0)
[    2.204701] mmc2: new high speed SDIO card at address 0001
[    2.214785] Freeing initrd memory: 12292K
[    2.294835] usb 1-1: New USB device found, idVendor=1d50, idP= 1.00
[    2.295636] usb 1-1: New USB device strings: Mfr=1, P=2, SerialNumber=3
[    2.296301] usb 1-1: Product: stm32f401xc
[    2.296685] usb 1-1: Manufaper
[    2.296844] Segment Routing with IPv6
[    2.297071] usb 1-1: SerialNumber: 0E003F000D5   2.297548] In-situ OAM (IOAM) with IPv6
[    2.298490] NET: Registered PF_PACKET protocol fam[    2.299342] 8021q: 802.1Q VLAN Support v1.8
[    2.299896] Ks_resolver registered
[    2.302339] registered taskstats version 1
[    2.302768] Loificates
[    2.310725] Loaded X.509 cert 'Build time autogenerated kernel key: 42e5c18a840d4bc611ff923795847e0908cd'
[    2.316927] zswap: loaded using pool zstd/z3fold
[    2.319277] Key type ._fscrypt registered
[    2.319761] Key
                  [    2.320139] Key type fscrypt-provisioning registered
[    2.325679] Btrfs loaded, crc32c=crc32c-generic, zoned=yes, fsverity=yes
[    2.327064] Key type encrypted registered
[    2.327602] AppArmor: AppArmor sha[    2.432415] dwmmc_rockchip ff520000.mmc: Successfully tuned p[    2.433309] mmc1: new HS200 MMC card at address 0001
[    2.434558] rockchip-drm display-subsystem: bound ff370000.vop (ops vop_component_ops)
[    2.435763] mmcblk1: mmc1:0001 A3A551 28.9 GiB
[    2.436210] dwhdmi-ro0.hdmi: Detected HDMI TX controller v2.11a with HDCP (inno_dw_hd[    2.438928] dwhdmi-rockchip ff3c0000.hdmi: registered DesignW I2C bus driver
[    2.441024] rockchip-drm display-subsystem: bound ff3c0000.hdmi (ops dw_hdmi_rockchip_ops)
[k1: p1 p2
[    2.442307] rockchip-drm display-subsystem: [drm] [    2.444136] mmcblk1boot0: mmc00 MiB
[    2.445646] [drm] Initializedockchip 1.0.0 20140818 for display-subsystem on minor 0
[    2.449654] mmcblk1boot1: mmc1:0001 A3A551 4.00 MiB
[    2.452078] rk3328-dmc ff780000.dmc: current ATF version 0x101
[    2.452672] dwmmc_rockchipc: IDMAC supports 32-bit address mode.
[    2.452732] dwmmc_rockchip ff500000.mmc: Using intern54023] dwmmc_rockchip ff500000.mmc: Version ID is 270a
[    2.454431] mmcblk1rpmb: mmc1:0001 A3rdev (241:0)
[    2.454660] dwmmc_rockchip ff500000.mmc: DW MMController at irq 46,32 bit host data width,256 deep fifo
[    2.459896] of_cfs_init
[    2.460304] of_cfs_init: OK
[    2.469695] mmc_host mmc0: Bus speed (slot 0) = 400000Hz (slot req 400000Hz, actual 400000HZ
[    2.486629] Freeing unused kernel memory: 4352K
[    2.487217] Run /init as init process
[    3.341730] gpio-syscon ff100000.syscon:gpio: can't read the data register offset!
[    3.402170] rockchip-u3phy ff470000.usb3-phy: vbus_drv is not assigned
[    3.443382] rockchip-u3phy ff470000.usb3-phy: Rockchip u3phy ly
[    3.457305] rockchip-drm display-subsystem: [drm] Cannot find[    3.476851] random: crng init done
[    3.554486] rk_gmac-dwmac ff550000.ethernet: IRQ eth_wake_irqnd
[    3.555125] rk_gmac-dwmac ff550000.ethernet: IRQ eth_lpi not found
[    3.555903] rk_gmac-dwmac ff550000.ethernet: PTP u[    3.556821] rk_gmac-dwmac ff550000.ethernet: clock input or o[    3.557564] rk_gmac-dwmac ff5Can not read property: tx_delay.
[    3.558232] rk_gmac-dwmac ff550000.ethernet: set tx_delay to 0x30
[    3.558806] rk_gmac-d50000.ethernet: Can not read property: rx_delay.
[    3.559460] rk_gmac-dwmac ff550000.ethernet0x10
[    3.560055] rk_gmac-dwmac ff550000.ethernet: integrated PHY? (yes).
[    3.560787] rk_gmac-dwmac ff550000.ethernet: cannot get clock clk_mac_refout
[    3.561510] rk_gmac-dwmac ff55mac_speed
[    3.567229] rk_gmac-dwmac ff550000.ethernet: init for RMII
[    3.605669] rk_gmac-dwmac ff550000.ethernet: User ID: 0x10, Synopsys ID: 0x35
[    3.606358] rk_gmac-dwmac ff550000.ethernet:         DWMAC1000
[    3.606851] rk_ac ff550000.ethernet: DMA HW capability register supported
[    3.607539] rk_gmac-dwmac ff55000hecksum Offload Engine supported
[    3.608225] rk_gmac-dwmac f50000.ethernet: COE Type 2
[    3.608711] rk_gmac-dwmac ff550000.ethernet: TX Checksum insertion supported
[    3.609469] rk_gmac-dwmac ff550000.ethernet: Wakn supported
[    3.610241] rk_gmac-dwmac ff550000.ethernet: Normal descriptors
[    3.610804] 550000.ethernet: Ring mode enabled
[    3.611348] rk_gmac-dwmac ff550000.ethernet: Enable RX Mitchdog Timer
[    4.084480] EXT4-fs (mmcblk1p2): mounted filesystem with writeback data mode. Opts: data=writ mode: none.
[    4.581485] systemd[1]: System time before build time, advancg clock.
[    4.604985] systemd[1]: Inserted module 'autofs4'
[    4.677417] systemd[1]: systemd 241 running in system mode. (AUDIT +SELINUX +IMA +APPARMOR +SMACK +SYSVINIT +UTMP +LIBCRYPTSETUP +GCRYPT +GNUTLS +ACL +XZ +LZ4 +SECCOMP +BLKID +ELFUTILS +KMOD -IDN2 +IDN -PCRE2 default-hierarchy=hybrid)
[    4.680387] systemd[1]: Detected architecture [    4.713790] systemd[1]: Set hostname to <mkspi>.
[    4.898247] dw-apb-uart ff130000.serial: forbid DMA for kerne[    5.139149] systemd[1]: Configuration file /usr/lib/systemd/se.conf is marked executable. Please remove executable permission bits. Proceeding anyway.
[    5.141898] systemd[1]: Configuratstem/armbian-ramlog.service is marked executable. Please remove executable permission bits. Proceeding anyway.
[    5.150009] systemd[1]: Configuration file /lib/systemd/system/armbian-zram-config.service isutable. Please remove executable permission bits. Proceeding any[    5.206274] systemd[1]: Configuration file /lib/systemd/systeize.service is marked executable. Please remove executable permission bits. Proceeding anyway.
[    5.210311] systemd[1]: Configuration file /lib/systemd/syste-monitor.service is marked executable. Please remove executable permission bits. Proceeding anyw[    5.244832] systemd[1]: Configuration file /etc/systemd/systeotate.service is marked executable. Please remove executable per. Proceeding anyway.
[    5.304251] systemd[1]: Configuration file /lib/systemd/systeted.service is marked executable. Please remove executable permission bits. Proceeding anyway.
[    5.815519] EXT4-fs (mmcblk1p2): re-mounted. Opts: commit=1,errors=remount-ro. Quota mode: no
Armbian 22.05.0-trunk Buster ttyS2

mkspi login: [   54.268013] Disabling IRQ #59
```