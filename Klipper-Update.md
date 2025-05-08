This article is partially based on the *Unofficial Klipper Update Guide* by **Savvas Efstratiadis** and introduces the MCU firmware update and UI deactivation for a seamless upgrade procedure.

# A Word of Warning

The method proposed here was tested on my printer, which is running since then. But these procedures consists of a lot of manual steps and subject to errors. **I take no responsibility if your printer bricks.**

I highly recommend buying an extra MakerBase eMMC module and the USB reader so you are always able to restore your printer to factory defaults.

Note that the procedure explains how to perform a backup, so you are always able to recover  your initial state.


# Prerequisites

[SSH Access](SSH-Access)

[Advanced SSH Access](Advanced-SSH-Access)


# Procedure

TODO

## Backup

Enter `root` user, typing:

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

As `mks` user:

```sh
 /home/mks/moonraker-env/bin/python3 -m pip install --upgrade pip
 rm /home/mks/moonraker/moonraker/components/file_manager/metadata.py
 ./kiauh/kiauh.sh
```

![kiauh-upgrade.jpg](images/kiauh-upgrade.jpg)

Update.

```sh
./kiauh/kiauh.sh
```

![kiauh-alpha.jpg](images/kiauh-alpha.jpg)

Alpha? No [4]

![kiauh-menu.jpg](images/kiauh-menu.jpg)

Update: [2]

Be patient. Takes a long time.

![kiauh-update.jpg](images/kiauh-update.jpg)

Update `ffluid` pressing [4].

![kiauh-ffluid.jpg](images/kiauh-ffluid.jpg)

Now update Moonraker: press [2].

```sh
cd /home/mks/moonraker-env
./bin/python3 -m pip install virtualenv --upgrade
cd ..
```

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

