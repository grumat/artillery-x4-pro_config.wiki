This article is partially based on the *Unofficial Klipper Update Guide* by **Savvas Efstratiadis** and introduces the MCU firmware update and UI service deactivation for a seamless upgrade procedure.

----

<big>***Important!** Please look at my [sourceforge.net](https://sourceforge.net/projects/artillery-sw-x4-klipper-images/) repository for ready made images.*</big>

----

# Advantages

The *Klipper* update improves the **Input Shaping** algorithm, which should reduce mechanical artifacts on your prints. The calibration algorithm for this feature was also improved and modulates two frequencies during the sampling. This should improve the selection of the correction algorithm.

[This changes are discussed here](https://www.reddit.com/r/klippers/comments/1h8pha8/did_input_shaper_changed_in_new_update/).

# A Word of Warning

The method proposed here was tested on my printer, which is running since then. But these procedures consists of a lot of manual steps and subject to errors. **I take no responsibility if your printer bricks.**

I highly recommend buying an extra MakerBase eMMC module and the USB reader so you are always able to restore your printer to factory defaults.

Note that the procedure explains how to perform a backup, so you are always able to recover  your initial state.


# Prerequisites

[SSH Access](SSH-Access)

[Advanced SSH Access](Advanced-SSH-Access)

For the sake of *documenting* the stuff you are doing, terminal commands have comments on the line stating with a `#`. This is only to help your understanding. You should type the fl=line with the command, ignoring the line with comment.

So for example:
```sh
# Enter super-user domain
sudo -i
# Exit super user domain
exit
```

You will type `sudo -i` when you want to enter the super-user domain and `exit` when you finish it.


# Procedure

Before starting, erase all print jobs of your printer. One of the most common problem of this printer is that your print job area fills your storage space completely up to the point that the system cannot boot anymore. Note that this printer is delivered with only 8GB of flash memory, which is really far from ideal.

The procedure shown on the next topics will affect the following services/applications:
- Backup of `mks` user area, for crash recovery
- Update the `kiauh` tool, which is the Klipper installer/updater script
- Update the Klipper Platform, which includes:
  - `fluidd` web interface service

Start an SSH login, like described in [SSH Access](SSH-Access).


## Enter Root User Domain

Enter the `root` user domain, typing:

```sh
# Enter super-user domain
sudo -i
```


## Backup

To backup your complete user settings, type:

```sh
cd /home
rsync -av mks/ backup
```


## Fixing Linux Updates Repositories

The current Linux distribution is no more supported, so we have to update repositories, suing the `root` user account:

```sh
nano /etc/apt/sources.list 
```

Within nano (the linux text editor) replace `deb.debian.org/debian` with `archive.debian.org/debian` in all entries. 

The whole list will now look something like this:

```sh
deb http://archive.debian.org/debian buster main contrib non-free 
#deb-src http://deb.debian.org/debian buster main contrib non-free 
deb http://archive.debian.org/debian buster-updates main contrib non-free 
#deb-src http://deb.debian.org/debian buster-updates main contrib non-free 
deb http://archive.debian.org/debian buster-backports main contrib non-free 
#deb-src http://deb.debian.org/debian buster-backports main contrib non-free 
deb http://archive.debian.org/debian-security buster/updates main contrib non-free 
#deb-src http://security.debian.org/ buster/updates main contrib non-free 
```
 
When completed, type Ctrl+X to exit, followed by typing Y to save, followed by **[Enter]** to keep the same filename. 


## Update Linux

As `root` user, lets update Linux:

```sh
apt update
apt upgrade
```

Confirm updates whenever asked.


## Install PIP3

PIP is used to install python packages:

```sh
apt install python3-pip
```


## Stop UI Services

Now we stop services so that the UI will not try to enter recovery mode:

```sh
systemctl stop makerbase-client.service
systemctl stop klipper.service
systemctl stop moonraker.service
```

## Preparation before upgrading Klipper

As `mks` user:

```sh
/home/mks/moonraker-env/bin/python3 -m pip install --upgrade pip
rm /home/mks/moonraker/moonraker/components/file_manager/metadata.py
cd /home/mks/moonraker-env
./bin/python3 -m pip install virtualenv --upgrade
cd ..
cd klippy-env/
./bin/pip install virtualenv --upgrade
cd ..
rm /home/mks/klipper/klippy/configfile.py
rm /home/mks/klipper/klippy/extras/fan.py
rm /home/mks/klipper/klippy/extras/gcode_move.py
rm /home/mks/klipper/klippy/extras/probe.py
rm /home/mks/klipper/klippy/extras/resonance_tester.py
rm /home/mks/klipper/klippy/extras/shaper_calibrate.py
rm /home/mks/klipper/klippy/extras/virtual_sdcard.py
rm /home/mks/klipper/klippy/gcode.py
rm /home/mks/klipper/klippy/kinematics/extruder.py
rm /home/mks/klipper/klippy/mcu.py
```

## Update Klipper Installation Tool

As `mks` user, run the update script:

```sh
 ./kiauh/kiauh.sh
```

> *During the use of this script, we update the services that cooperatively forms the Klipper Installation. The superuser account is needed sometimes and it asks for password. As always, type `makerbase`*

The following should be displayed:

![kiauh-upgrade.jpg](images/kiauh-upgrade.jpg)

Proceed with the update by typing the "**Y**" key.

After it updates the tool it exits the script.

## Klipper Platform Services Update

Start the `kiauh`:

```sh
./kiauh/kiauh.sh
```

The following menu should be displayed:

![kiauh-alpha.jpg](images/kiauh-alpha.jpg)

For our case we just need a regular use, so choose option **4)** by typing the "**4**" key.

This will open the main menu, shown below:

![kiauh-menu.jpg](images/kiauh-menu.jpg)

Because we want to update the services, we choose option **2)**.

Be patient, it may take a long time to check all online versions. But then the following screen appears:

![kiauh-update.jpg](images/kiauh-update.jpg)

First update `fluidd` by pressing "**4**".

Exit this tool after the update.

![kiauh-ffluid.jpg](images/kiauh-ffluid.jpg)

As `mks` user type:

```sh
./kiauh/kiauh.sh
```

Now update Moonraker: press "**2**" for the update menu and "**2**", again, to update moonraker.

> Note that the script holds information on the web and it updates the screen **very slowly**.

![kiauh-moonraker.jpg](images/kiauh-moonraker.jpg)

After this press **4** to update `fluidd`.

At last press **1** to update `Klipper` (expect long freezes during the update).

Now we have to build firmware for both MCUs.

The first MCU is only responsible for the Input shaping sensor and runs directly under Linux:

```sh
cd /home/mks/klipper
make menuconfig
```

First the linux MCU:

![firmware-linux.jpg](images/firmware-linux.jpg)

```sh
# Build files and save it to your Linux system
make flash
```

The second CPU is responsible for almost any peripheral of your printer. Now make firmware for the 2nd MCU, like this:

```sh
# Clean previous build files
make clean
# Enter configuration menu
make menuconfig
```

![make-menuconfig.jpg](images/make-menuconfig.jpg)

The settings are:
- Microcontroller Architecture: STM32
- Processor Model: STM32F401
- Bootloader offset: No bootloader
- Clock Reference: 8 MHz
- Communication interface: PA11/PA12

```sh
# build the firmware
make
```

This compiles the firmware but does not flash it to the µC.

We save the original firmware and store the correct one;

```sh
mv ~/klipper.bin ~/klipper.artillery.bin
cp out/klipper.bin ~/
cd ..
```

## Install Firmware on the MCU

*Now read carefully. **<big>All tests I did, shows that there is no need to update the factory default firmware and everything seems to work fine.**</big>*

But if you want to maximize compatibility, I strongly recommend doing the steps on this chapter.

If you are in doubt, consider the following:
- Install for perfect compatibility
- Install it to benefit from all recent bug fixes
- <big>**Factory default software is not compatible with this firmware. It will freeze during boot.**</big>
- You can always switch to the original firmware following the instructions on this chapter, even on a frozen printer, using the [Terminal Access](Terminal-Access-Using-COM-Port).

Writing the new firmware goes like this:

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

To list all detected DFU devices, type:

```sh
dfu-util -l
```

Expect at least one detected device.

To flash new firmware, write the following command

```sh
dfu-util -a 0 -i 0 -s 0x08000000:0x10000 -D /home/mks/klipper.bin
```

> IMPORTANT NOTICE: If you want to run the old firmware you have to downgrade the MCU firmware. The original image will freeze during boot. But this can be recovered even there, by the use of the Terminal connection. Just repeat this steps on the factory firmware and restart your printer again.

Now release the MCU from DFU mode:

```sh
echo 1 > /sys/class/gpio/gpio86/value
```

Also reset the MCU, so it restart in normal run mode:

```sh
echo 0 > /sys/class/gpio/gpio83/value
# Wait at at least 0.5 sec before commanding the next line
echo 1 > /sys/class/gpio/gpio83/value
```

## Update Configuration

```sh
cd ~/moonraker
./scripts/data-path-fix.sh
```

Copy files for the UI panel:

```sh
sudo -i
cp /home/mks/klipper/klippy/configfile.py .
cp /home/mks/klipper/klippy/kinematics/extruder.py .
cp /home/mks/klipper/klippy/extras/fan.py .
cp /home/mks/klipper/klippy/extras/gcode_move.py .
cp /home/mks/klipper/klippy/extras/heater_bed.py .
cp /home/mks/klipper/klippy/extras/probe.py .
cp /home/mks/klipper/klippy/extras/resonance_tester.py .
cp /home/mks/klipper/klippy/extras/shaper_calibrate.py .
cp /home/mks/moonraker/moonraker/components/timelapse.py .
cp /home/mks/klipper/klippy/extras/virtual_sdcard.py .
```


### Start Klipper

Now start Klipper

```sh
systemctl start klipper.service
systemctl start moonraker.service
exit
```

Use the web interface to edit the configuration files. 
You will see a series of errors. Lets fix them:

- Edit `printers.cfg` and browse to the `[printer]` section. Add a `#` in front of `max_accel_to_decel: 5000`
- Edit `moonraker.cfg`:
  - Put a `#` for the `enable_debug_logging` key in section `[server]`
  - Put a `#` for the `database_path` key in section `[database]`
  - Put a `#` for the `config_path` key in section `[file_manager]`
  - Put a `#` for the `log_path` key in section `[file_manager]`

Save and restart Klipper.

# Restarting Klipper

Finally, you have to reenable your printer services, so you can use it in a normal way:

```sh
systemctl start makerbase-client.service
```

