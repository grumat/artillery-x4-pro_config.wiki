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


# Appendix 1: Repair Activities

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



# Appendix 2: Source Code Documentation

| Attribute | Value |
|-----------|-------|
| Programming Language | Python 3.11 |
| Graphic Interface | Standard tkinter |
| Serial Port Library | pySerial |


## General Architecture

The next topics covers the implementation details. Script can be downloaded from the repository.

### Automatic Serial Port Detection

Implemented in the `FindSerialPort()` function.

The pySerial Library allows one to list the serial ports. It also collects the VID/PID values for each instance. This is used to filter only serial ports having PID=1A86 and PID=7523, which matches the hardware provided by Artillery. This way other devices are not considered.

Error conditions are:
- No port having this PID/VID found
- More than one instance was found. user have to disconnect unnecessary USB connections hardware to continue.

### Serial Connection (`Conn` class)

A dedicated class was created to handle the serial connection. The class is called `Conn` and the main challenge here ist to handle serial port echo received by the Linux terminal.
Interestingly, this terminal also performs CR+LF expansion.

I noticed during tests that the 1,500,000 bauds were very instable. Some USB ports have better results using a 1,497,600 baud. It was not conclusive, because even a USB hub connected between produced different results.

I read in some MKSPI forum that the Arbian Linux has a 115,200 baud fallback if you like. And this was the way to go. With this speed we are quite slower, but error rates are nearly inexistent.

Regarding 115,200 rate, I could notice the following:
- The first response bytes are trash and can be completely discarded.
- Once Armbian switches to 115,200 bauds, it never switches back. You cannot reconnect with high rates and a reboot is necessary.


#### Connection Details

Considering the 115,000 baud issues described above, the connection is established on class construction time, an the following is done:
- A loop tries 10 times to receive the Linux login prompt and start connection, before giving up.
- The case were a session is still open, rare, but happens, is detected when the bash prompt is received. In this case an `exit` command is issued, so that a new login session starts.
- As soon as the *password prompt* is received, the connection sends the standard `makerbase` password.
- When the login starts, the connection class continuously reads lines discarding them, which is the *welcome message* of Arbian.

The first problem that I noticed is that the **Artillery SW-X4 Plus** firmware has a bug that happens in this *welcome message*, where the following message happens:
```
Warning: a reboot is needed to finish resizing the filesystem
Please reboot the system as soon as possible
```

This issue, when present, a `True` value is stored on the `self.resizing_issue` member. 


#### Exiting Connection

Another feature that this class implements is the automatic logout at the end of the connection. This is handled by the `__exit__()` method. 

There are two ways to make this, which is controlled by the `self.reboot_on_exit` flag. On a normal situation where the complete recovery steps are done, this flag is set to `True`, which issues a `reboot` command. The other option is to simply execute the `exit` command, which is the usual way when the process interrupts for whatever reason.

Regardless of the way it ends, the connection breaks here and we free all devices.


#### Writing Data (`Write()` method)

This is an important that sends messages to the printer. Messages are received as argument for that method, which uses internal Python String representation. It has to be decoded to bytes format before sending to the printer (this is essentially a formality of Python, since it is a UTF-8 to UTF-8 conversion).

Data is written to the serial port and a flush command is issued so that the transmission can complete. Just after that, the same amount of bytes are read, considering that CR+LF expansion happens on this connection. This is required to clear the echo caused by the terminal service of Linux.

Transmitted information is also sent to the log file.


#### Reading a Line (`ReadLine()` method)

The input queue is tested and a 200 ms sleep is issued if no information is present. This is required, since commands may have a delay to return a response.

The routine fetches byte by byte until the `\n` is received, indicating the end of a line.

When a line is complete, it is decoded to the internal Python string representation. Before exiting, `CR+LF` sequences are converted to simple Unix form.

Received information is also sent to the log file.


#### Extended Line Read (`ReadLineEx()` method)



### Fix for card resize bug

This issue is usually not present on the **SW-X4 Pro** firmware. 

This will be later handled by the *Fix for card resize bug* step. In the case the issue is not present, a <big>&#x26d2;</big> mark is added to that row.
