This article is partially based on the *Unofficial Klipper Update Guide* by **Savvas Efstratiadis** and introduces the MCU firmware update and UI service deactivation for a seamless upgrade procedure.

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


# Procedure

Before starting, erase all print jobs of your printer. One of the most common problem of this printer is that your print job area fills your storage space completely up to the point that the system cannot boot anymore. Note that this printer is delivered with only 8GB of flash memory, which is really far from ideal.

The procedure shown on the next topics will affect the following services/applications:
- Backup of `mks` user area, for crash recovery
- Update the `kiauh` tool, which is the Klipper installer/updater script
- Update the Klipper Platform, which includes:
  - `fluidd` web interface service

Start an SSH login, like described in [SSH Access](SSH-Access).


## Backup

Enter the `root` user domain, typing:

```sh
sudo -i
cd /home
rsync -av mks/ backup
apt update
apt upgrade
apt install python3-pip
systemctl stop makerbase-client.service
systemctl stop klipper.service
exit
```

## Update Klipper Installation Tool

As `mks` user:

```sh
 /home/mks/moonraker-env/bin/python3 -m pip install --upgrade pip
 rm /home/mks/moonraker/moonraker/components/file_manager/metadata.py
```

Run the update script:

```sh
 ./kiauh/kiauh.sh
```

> *During the use of this script, we update the services that cooperatively forms the Klipper Installation. The superuser account is needed sometimes and it asks for password. As always, type `makerbase`*

The following should be displayed:

![kiauh-upgrade.jpg](images/kiauh-upgrade.jpg)

Proceed with the update by typing the "**Y**" key.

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
cd /home/mks/moonraker-env
./bin/python3 -m pip install virtualenv --upgrade
cd ..
./kiauh/kiauh.sh
```

Now update Moonraker: press "**2**" for the update menu and "**2**", again, to update moonraker.

Exit this tool after the update.

Update Klipper

```sh
rm /home/mks/klipper/klippy/configfile.py
rm /home/mks/klipper/klippy/extras/fan.py
rm /home/mks/klipper/klippy/extras/probe.py
rm /home/mks/klipper/klippy/extras/resonance_tester.py
rm /home/mks/klipper/klippy/extras/shaper_calibrate.py
rm /home/mks/klipper/klippy/extras/virtual_sdcard.py
rm /home/mks/klipper/klippy/gcode.py
rm /home/mks/klipper/klippy/kinematics/extruder.py
rm /home/mks/klipper/klippy/mcu.py
```

![kiauh-moonraker.jpg](images/kiauh-moonraker.jpg)

```sh
cd klippy-env/
./bin/pip install virtualenv --upgrade
cd ..
```

```sh
cd /home/mks/klipper
make menuconfig
```

![make-menuconfig.jpg](images/make-menuconfig.jpg)

```sh
make
```

Compiling

```sh
cp out/klipper.bin ~/
cd ..
```

```sh
sudo -i
echo out > /sys/class/gpio/gpio83/direction
echo out > /sys/class/gpio/gpio86/direction
```

Enter DFU mode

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

Flash new firmware:

```sh
dfu-util -a 0 -i 0 -s 0x08000000:0x10000 -D /home/mks/klipper.bin
```

```sh
echo 1 > /sys/class/gpio/gpio86/value
```

Also reset the MCU, so it restart in normal run mode:

```sh
echo 0 > /sys/class/gpio/gpio83/value
# Wait at at least 0.5 sec before commanding the next line
echo 1 > /sys/class/gpio/gpio83/value
```

Finally, you have to reenable your printer services, so you can use it in a normal way:

```sh
systemctl start klipper.service
systemctl start moonraker.service
systemctl start makerbase-client.service
exit
```

```sh
sudo nano /etc/apt/sources.list 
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
deb http://security.debian.org/ buster/updates main contrib non-free 
#deb-src http://security.debian.org/ buster/updates main contrib non-free 
```
 
When completed, type Ctrl+X to exit, followed by typing Y to save, followed by **[Enter]** to keep the same filename. 

```sh
cd ~/moonraker
./scripts/data-path-fix.sh
```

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

