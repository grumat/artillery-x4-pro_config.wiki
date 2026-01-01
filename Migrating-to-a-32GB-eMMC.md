This article shows you how to migrate your entire 8GB setup to a new 32GB eMMC card.

# Introduction

This printer, like many others, is based on the MakerBase MKS SKIPR design. Because it is a lower priced product it comes with a 8GB eMMC, which offers a limited storage space. If you want to store lots of `.gcode` files an video recordings you will easily hit your free storage limit

For less than 20 bucks you can upgrade your printers flash memory size. Just search for "Makerbase eMMC 32GB" on Amazon or AliExpress. 

Also make sure to buy the eMMC USB Adapter, so that you can attach the memory card onto your PC. This image shows you how they look like:

![makerbase-adapter-memory.jpg](images/makerbase-adapter-memory.jpg)


# Pre-Requisites

You have to download and install a software called rufus, and the official site is [rufus.ie/en](https://rufus.ie/en/). Choose either the *portable* or the *Windows x64* version.

Download and extract [qemu-img-windows](https://cloudbase.it/qemu-img-windows/). Extract it on your Downloads folder (Windows creates the `qemu-img-windows` folder)

For additional configurations you need [SSH Access](SSH-Access) or [Terminal Access Using COM Port](Terminal-Access-Using-COM-Port).


# Description of the Procedure

The following sub-topics shows the procedure


## 1) Connecting  8GB eMMC to your PC

On your printer:
- Make sure your printer is off
- Remove the power cord
- Open the bottom cover
- Remove the eMMC card from your printer:

This shows the location of the eMMC:

![emmc-on-mainboard.jpg](images/emmc-on-mainboard.jpg)

Attach it to the MakerBase eMMC adapter and insert into a free USB port.

Sometimes Windows tells you that the disk you've inserted may need to be checked. Feel free to do it, and avoid the continuing complain.


## 2) Saving the Card Contents

Disconnect any unnecessary USB cards or Flash Memory readers.

Open Rufus, which looks like this:

![rufus-start.jpg](images/rufus-start.jpg)

Now click at the **Show advanced drive properties. This will enable the image save button:

![rufus-save.jpg](images/rufus-save.jpg)

You have to select your USB flash memory , which is listed on the **Device** box. If you removed all unnecessary USB flash drives you will only have a single option, which could be `BOOT (D:)`, `BOOT (E:)`, `BOOT (F:)`, ... depending on your PC installation.

Now click the **Save button** highlighted in the previous picture.  
Rufus opens the **Save As dialog**. Select your user's `Downloads` folder, the VHD format and name your file `My8gbBoot.vhd`:

![rufus-save-original.jpg](images/rufus-save-original.jpg)

Then click the **[Save]** button. 

Your image cloning should happen in the next minutes, which you can follow in the progress bar:

![rufus-save-progress.jpg](images/rufus-save-progress.jpg)

After this you have a clone of your disk.


## 3) Convert Image

When finished press the **[Close]** button, then eject the card properly.

![eject-card.jpg](images/eject-card.jpg)

Press "Windows Key" + "R" on your keyboard, to open the **Run Dialog**. Type `cmd` and **[ENTER]**.

On the command prompt, type (or use copy/paste) the following command:
```bat
"%USERPROFILE%\Downloads\qemu-img-win-x64-2_3_0\qemu-img.exe" convert -f vpc -O raw "%USERPROFILE%\Downloads\My8gbBoot.vhd" "%USERPROFILE%\Downloads\My8gbBoot.img"
```

This converts the VHD to IMG.


## 4) Save Image to the 32GB Flash Card

Now replace your old eMMC card by the new 32GB card on the USB Adapter. Then insert it on your PC.

Open rufus again.

You have to select your proper **Device**, on the **Boot Selection** select the *Disk or ISO image* and click on the **[SELECT]** button:

![rufus-select-image.jpg](images/rufus-select-image.jpg)

A **file open dialog** opens, where you select the `My8gbBoot.img` file, that you previously converted. Click the **[START]** button to write the image.

> You can also use Balena-ETCHER if you prefer.


## 5) Resizing Partition

After writing the image, do the following:
- Eject the flash drive from your PC
- Disconnect the USB Adapter from the USB port
- Remove the eMMC from the USB Adapter
- Reconnect the eMMC to your printer main-board
- Connect power cord
- Turn printer on
- Wait until it boots

Now connect to the printer using the Putty terminal.

Now verify free disk space:

```sh
df -h
```

You should obtain something similar to:

```
Filesystem      Size  Used Avail Use% Mounted on
udev            417M     0  417M   0% /dev
tmpfs            98M  4.2M   94M   5% /run
/dev/mmcblk1p2  6.6G  5.2G  1.4G  80% /
tmpfs           489M     0  489M   0% /dev/shm
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
tmpfs           489M     0  489M   0% /sys/fs/cgroup
tmpfs           489M     0  489M   0% /tmp
/dev/mmcblk1p1  256M  107M  150M  42% /boot
/dev/zram1       49M   14M   32M  30% /var/log
tmpfs            98M     0   98M   0% /run/user/1000
```

So, your `/dev/mmcblk1p2` partition is still the same size as before.

This requires a trick. Type the following commands to resize your partition:

```sh
sudo -i
systemctl enable armbian-resize-filesystem.service
reboot
```

Wait for the reboot. Reopen your Putty terminal and type the following:

```sh
df -h
```

Which results something similar to:

```
Filesystem      Size  Used Avail Use% Mounted on
udev            417M     0  417M   0% /dev
tmpfs            98M  7.9M   90M   8% /run
/dev/mmcblk1p2   28G  5.2G   23G  19% /
tmpfs           489M     0  489M   0% /dev/shm
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
tmpfs           489M     0  489M   0% /sys/fs/cgroup
tmpfs           489M     0  489M   0% /tmp
/dev/mmcblk1p1  256M  107M  150M  42% /boot
/dev/zram1       49M   12M   34M  26% /var/log
tmpfs            98M     0   98M   0% /run/user/1000
```

Here we can see that the `/dev/mmcblk1p2` has 28GB.

