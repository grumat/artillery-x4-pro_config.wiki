This section describes the procedure to unbrick a printer that still has SSH access.


# Resources

These are the resources required for this article.


## Factory Default Restore Archive

The main printer information required to run the Klipper firmware ar stored in the `/home/mks` user directory.

I provided a copy extracted from the original image downloaded from the Artillery Support pages.

I've shared them in a Mega account and you should select the one that matches your printer model:

- [Artillery SW4 Pro](https://github.com/grumat/artillery-x4-pro_config/releases/download/User_Profiles/sw4pro-factory.tar.bz2): sw4pro-factory.tar.bz2
- [Artillery SW4 Plus](https://github.com/grumat/artillery-x4-pro_config/releases/download/User_Profiles/sw4plus-factory.tar.bz2): sw4plus-factory.tar.bz2

> On the **background** section below I described How I generated these files.

## SSH or Serial Port Access

Like the title already states. Please look at [this guide](SSH-Access).

Alternatively you can use the [Terminal Access Using COM Port](Terminal-Access-Using-COM-Port).

## USB Flash Drive

A FAT232 formatted USB drive having 500 MB free.


# Recovery Procedure

## Preparations

Follow this steps:
- Download the Archive having the factory default settings.
- Copy this file into the root directory of your USB flash using normal Windows Explorer.  
![copy-file-fs8.png](images/copy-file-fs8.png)
- Eject the USB flash drive using the [Safely remove drive](https://support.microsoft.com/en-us/windows/safely-remove-hardware-in-windows-1ee6677d-4e6c-4359-efca-fd44b9cec369#:~:text=Use%20the%20system%20tray%20icon%20*%20In,Safely%20Remove%20Hardware%20and%20Eject%20Media%20icon.&text=*%20In%20the%20menu%20that%20pops%20up%2C,hardware%20device%20that%20needs%20to%20be%20removed.) tool on your system tray.
- Insert the USB drive into your printer USB port


## Recovery

This is the procedure:

Open the [SSH Access](SSH-Access).

Activate the `root` account, by typing:

```sh
sudo -i
```

Please make sure that the USB flash drive was correctly detected:

```sh
df -h
```

Shows something like to this:

```
root@mkspi:~# df -h
Filesystem      Size  Used Avail Use% Mounted on
udev            417M     0  417M   0% /dev
tmpfs            98M   11M   88M  11% /run
/dev/mmcblk1p2   29G  7.4G   21G  27% /
tmpfs           489M     0  489M   0% /dev/shm
tmpfs           5.0M  4.0K  5.0M   1% /run/lock
tmpfs           489M     0  489M   0% /sys/fs/cgroup
tmpfs           489M  8.0K  489M   1% /tmp
/dev/mmcblk1p1  256M  107M  150M  42% /boot
/dev/zram1       49M  3.4M   42M   8% /var/log
tmpfs            98M     0   98M   0% /run/user/1000
tmpfs            98M     0   98M   0% /run/user/0
/dev/sda1       7.5G  515M  7.0G   7% /home/mks/gcode_files/sda1
```

As a standard, the printer mounts the disk in `/home/mks/gcode_files/sda1`, which, in my case, is shown on the last line.

Now enter the `mks` home directory:

```sh
cd /home/mks
```

Stop services:

```sh
systemctl stop moonraker.service
systemctl stop klipper.service
systemctl stop makerbase-client.service
```

Your printer UI will be unresponsive now.

- Restore the home directory for a **Sidewinder X4 Plus**:

```sh
tar -xvj --overwrite -f /home/mks/gcode_files/sda1/sw4plus-factory.tar.bz2 .
```

- Restore the home directory for a **Sidewinder X4 Pro**:

```sh
tar -xvj --overwrite -f /home/mks/gcode_files/sda1/sw4pro-factory.tar.bz2 .
```

This will extract a lot of files. Just be patient.

When this is ready, just reboot the printer:

```sh
reboot
```

This will terminate the ssh session. Wait until the printer reboots. 


## Additional Information

The printer needs to be completely configured: WIFI, Z-Offset, Bed Mesh, PID...

Hope it helps...

If this does not recover your printer then you need to perform the [Reflashing eMMC Firmware](Reflashing-eMMC-Firmware) article.



# Background

This section describes how I obtained the recovery archives. This is just informative and you can ignore it, since this steps where already done by me and shared on the links above.

These are the steps:

- Downloaded the image from the support site.
- Followed the instructions on [Reflashing-eMMC-Firmware](Reflashing-eMMC-Firmware) to install it to a 8GB USB flash drive  
*It is not required to use a eMMC disk for this operation.*
- Insert the USB flash drive to your printer
- Open SSH and enter `root` account: `sudo -i`
- Note that the printers auto-mounter loads the FAT boot partition in `/home/mks/gcode_files/sda1`
- The files that we are interested are on the `sda2` partition, which is not automatically mounted
- Enter `/home/mks/Desktop` with `cd /home/mks/Desktop/`
- Create a directory for the `sda2` partition: `mkdir sda2`
- Mount the partition on the new folder: `mount /dev/sda2 sda2`
- Change to the home directory of the USB drive: `cd sda2/home/mks/`
- Create the archive: `tar cvjf /home/mks/sw4plus-factory.tar.bz2 .`
- Cleanup: `cd /home/mks/Desktop/`, `umount sda2` and `rmdir sd2`
- Use **WinSCP** to copy the file to Windows.
- Share the file on a cloud drive, since github does not allow a file that big (and I want to avoid the use of `git lfs`).

> Please note that this guide can be performed on a Linux machine, which would run much faster. This was done for the fun of using a printer as a Desktop Linux...