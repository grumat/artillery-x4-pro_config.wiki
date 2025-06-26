This article describes the use of the automatic *unbrick* tool developed by me.

# Download Link

The tool can be found on my Sourceforge repository in the following area: 
- [https://sourceforge.net/projects/artillery-sw-x4-klipper-images/files/Unbrick/](https://sourceforge.net/projects/artillery-sw-x4-klipper-images/files/Unbrick/)

> Note that the Python source code is available on the repository.

## Advice

I developed the tool as a last resort when your printer stops responding. Theoretically it also works on a normal printer and will fix and clean all oblivious files forgotten by the original firmware developers.  
I also evaluated log messages and fixed issues found on them.

After the execution, **all gcode files** and **graphic miniatures** will be cleaned from your previous print jobs and free space will be at its optimum stand, even better than on the original firmware.

It should be OK to use it on a working printer to optimize space, but at your own risk. Consider the software as a *beta stage*. If you have ways to reflash your eMMC in case of an unrecoverable situation then you should have no fear.

I do not profit from this tool, and you are getting it free and the use means you are accepting the risks. But if you need help use the sf.net or github.com to post issues.


# Requirements

To unbrick a printer, the following requirements are needed:
- Download the tool on the provided link
- A Windows 10/11 Compatible PC
- A regular USB-C data cable


# Unbricking a Printer

Usually a bricked printer does not open the display if it encounters an issue. The following topics will describe the process.


## Starting the Process

Turn your printer on and way at least 2 minutes before starting. Usually a bricked printer still have Linux access on the terminal and the tool will use this way to fix issues that are known to me. 

Then connect the USB-C Cable to your PC and your printer. Windows should detect the connection and eventually install drivers to support the connection.

Now double click the tool and the following image should be displayed:

![unbrick-open.jpg](images/unbrick-open.jpg)

This lists all operations that will be performed on your printer.

To start click the **[Run]** button.

The first attempt may be difficult, because the tool uses a fall-back speed of 115200 BAUD, instead of the normal 1500000 BAUD, because we need an error free connection, which is not always the case at very high speeds.

> *Kill the application if it freezes and try a second time, when the printer finally switches to the desired speed.*


## Fixing Issues

The process is automated and does not require user intervention. The tool shows the progress like this:

![unbrick-run.jpg](images/unbrick-run.jpg)

Please note that the tool displays the available disk space. This is the major source of problems, since a 8GB card is not too much and if it fills up then nothing really works.

> *I discuss steps to upgrade your printer to 32GB in the* [Migrating to a 32GB eMMC](Migrating-to-a-32GB-eMMC) *article.*


## Rebooting Printer

After a minute or so, the process ends and the tool restarts your printer automatically. Is not uncommon that during the boot an automatic *check disk* happens issued by the Linux OS. So the reboot time can be **very long**.

![unbrick-reboot.jpg](images/unbrick-reboot.jpg)


# Appendix: Repair Activities

The main issue handled by this program is related to disk space.

The tool present all running activities in a graphical way, but many of them are related to taking control of the environment.  
The next topics describes only the activities that actually have an influence on the final result.

> *If you connect to your printer using PuTTY, you can follow the terminal commands described next and perform the unbrick manually.*


## Stopping Services

There are 4 important services running on the printer that could have negative effects during the printer recovery:
- Makerbase Client Service
- Makerbase Webcam Service
- Moonraker Service
- Klipper Service

To stop these services the tool issues four commands:
```sh
systemctl stop makerbase-client
systemctl stop makerbase-webcam
systemctl stop moonraker
systemctl stop klipper
```

## Getting Free Disk Space

To control the effectiveness of the data cleanup the first operation is to check the current disk usage state:

```sh
df -k
```

Lines for the mount point `/` and `/boot` are collected. Summing them up you have the approximate card size.

## Erasing .gcode files

The following command is used to erase all .gcode files:

```sh
rm /home/mks/gcode_files/*
```

## Erasing miniature files

The following command is used to erase all miniature files (those displayed on the display panel):

```sh
rm /home/mks/simage_space/*
rm -rf /home/mks/gcode_files/.thumbs
```

## Erasing log files

The following command is used to erase existing log files:

```sh
rm /home/mks/klipper_logs/timelapse/*
rm /home/mks/klipper_logs/*
rm /home/mks/Desktop/myfile/ws/debug_log.txt
```

Note that the last file is never rotated and seems to be produced by the Graphical display service. This increases forever until the system collapses.

## Erasing clutter files

Artillery software development just left tons of clutter files in the flash card, some are naturally produced by system tools and others are just trash. These reduces the amount of usable space.  
The commands follows:

```sh
rm /home/mks/.bash_history
rm /home/mks/.gitconfig
rm /home/mks/.viminfo
rm /home/mks/auto-webcam-id.sh
rm /home/mks/moonraker-obico-master.zip
rm /home/mks/moonraker-timelapse-main.zip
rm /home/mks/plrtmpA.160
rm /home/mks/update_3b3bdc8.deb
rm /home/mks/update_50701cc.deb
rm /home/mks/update_f263f3d.deb
rm /home/mks/webcam.txt
rm /home/mks/Desktop/myfile/database.db
rm /home/mks/Desktop/myfile/ws.bak/build/mksclient
rm -rf /home/mks/moonraker-timelapse-main
```

Some of these files are only present on **SW-X4 Pro** and other only on **SW-X4 Plus**.

## Fix File Permission

If you inspect boot log using `dmesg` you will see that some file permission complains exists. These command fixes them:

```sh
chmod a-x /usr/lib/systemd/system/systemd-journald.service.d/override.conf
chmod a-x /lib/systemd/system/armbian-ramlog.service
chmod a-x /lib/systemd/system/armbian-zram-config.service
chmod a-x /lib/systemd/system/armbian-hardware-optimize.service
chmod a-x /lib/systemd/system/armbian-hardware-monitor.service
chmod a-x /etc/systemd/system/logrotate.service
chmod a-x /lib/systemd/system/bootsplash-hide-when-booted.service
```

## Fix for card resize bug

This issue is usually not present on the **SW-X4 Pro** firmware and if it's already fixed a <big>&#x26d2;</big> mark is added to step.

The command to fix this issue is:

```sh
systemctl disable armbian-resize-filesystem
```

## Enabling Services

If for whatever reason one of these services are disabled, printer will not work. So lets make sure they are correctly registered:

```sh
systemctl enable makerbase-client
systemctl enable makerbase-webcam
systemctl enable moonraker
systemctl enable klipper
```

## New Disk Space State

Before restarting services we get free space again, so that the user can hav a picture of how much space was obtained:

```sh
df -k
```

## Starting Services

This is just a formality, since we will reboot the printer next:

```sh
systemctl start makerbase-client
systemctl start makerbase-webcam
systemctl start moonraker
systemctl start klipper
```

## Rebooting

A fresh reboot is performed, so we make sure that file system check runs (aka `fsck`). This s registered on the `/boot/extlinux/extlinux.conf` to be performed on every reboot.

```sh
reboot
```

