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
E: The repository 'http://deb.debian.org/debian buster-backports Release' no longer has a Release repository can't be done securely, and is therefore disabled by default.
N: See apt-secure(8) reaction and user configuration details.
N: Repository 'http://sy.debian.org buster/updates InRelease' changed its 'Suite' value from 'oldstable' to 'oldstable'
N: Repository 'http://deb.dorg/debian buster InRelease' changed its 'Version' value from '10.12' to '10.13'
N: Repository 'http://deb.debian.org/debian bu InRelease' changed its 'Suite' value from 'oldstable' to 'oldoldrepository 'http://deb.debian.org/debian buster-updates InRelease' changed its 'Suite' value from 'oldoldstable-updates'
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

