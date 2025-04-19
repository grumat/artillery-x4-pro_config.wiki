This article briefly introduces to the SSH access to your Artillery SW4 printer.


# Required Resources

Below I describe the required resources.


## PuTTY SSH terminal

Download [PuTTY](https://www.putty.org/) from its [website](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). For most users, the **64-bit x86** is the option to go. 

Install it on your PC.


## IP Address of your Artillery SW4 Printer


On your printer, select the **[Set]** button and the **[Net]** tab. This will display a picture similar to the following:

![ip-address-fs8.png](images/ip-address-fs8.png)

Take note of your IP address, which varies from case to case. In my case it is `192.168.0.171`.


# Steps to Access the SSH Terminal

Open PuTTY which displays a connection dialog like this:

![putty-open-fs8.png](images/putty-open-fs8.png)

Type in the **Host name (or IP address)** the IP value of your printer, then press the **[Open]** button.

> Because SSH is a secure protocol, on the first time access, PuTTY will take the identification keys that identify the server (yes, your printer has a SSH server) and will show you so it can keep it for the next time it does an access. In the case of an attack or some complete new printer installation, this key would change.

![putty-accept-key-fs8.png](images/putty-accept-key-fs8.png)

Confirm the server key by pressing the **[Accept]** button.

Next the connection is made and a login prompt is displayed. For the login use `mks` and the password `makerbase`. This is the default user access for a [MakerBase SKIPR](https://makerbase3d.com/product/skipr-board-with-quad-core-64bits-soc-stm32f407vet6-onboard-runs-klipper-with-emmc-for-voron-vs-raspberry-pi-raspi/) main board, which this product is based on.  
Artillery kindly preserved this information unchanged, which lets us tinker our printers.

You should press **[Enter]**/**[Return]** after each login and password. Then the following screen should appear:

![putty-login-fs8.png](images/putty-login-fs8.png)

> Actually there are a lot of printers which are derived from this board, like Klipper models from Elegoo, BIQU, TRONXY and probably others.

> **WARNING!!!** Note that the inadvertent use of SSH may brick your printer.

This is a Linux terminal (actually an Armbian distro) and usual Debian command are available, like OS upgrades and others.

# Creating a Local Backup

To create a local backup of your printer, so you are able to do some disaster recovery follow these instructions.

Enter `root` user, typing:

```sh
sudo -i
```

This command may ask you the password. repeat the same password used during the login.

Please check available space, typing:

```sh
df -h
```

Make sure you have at least 1.4 GB free. If not, try cleaning some space by erasing files in:
- `/home/mks/gcode_files`
- `/home/mks/simage_space`
- `/home/mks/Videos`
- `/home/mks/plrtmpA.*`

If enough space is available, enter the home directory:

```sh
cd /home
```

Make the backup using the following command:

```sh
rsync -av mks/ backup
```

This will create the `/home/backup` folder with an exact copy of the `/home/mks`.

## Restoring backup 

In the case you want to restore the backup, it is very similar to the previous, using the following commands.

Change to `root` user (not required if you are already using the root account):

```sh
sudo -i
```

Change to home directory:

```sh
cd /home
```

Restore backup removing all other files:

```sh
rsync -av --delete backup/ mks
```

# Brief Description of a Failed Attempt

Like most Klipper distribution, you type `./kiauh/kiauh.sh` for the update tool, which **I strongly advise against it**. I did the following steps before I **brick** my printer:
- Script has updates, I updated it
- All installed klipper elements has updates and I installed them
- After installing the Python layer it detects that the STM32 MCU that controls the hardware is outdated and complains
- At this point the UI process detects that the printer has an Issue and enters a recovery mode.
- In this recovery mode it will just write the old firmware back to the MCU and a recursion starts.
- By the way, the UI program is the `/home/mks/Desktop/myfile/ws/build/mksclient` which you can stop/kill

> I came to the point that I didn't have a reason to upgrade Klipper, since there is no real *news* for a printer with the current technology. I recovered the printer by restoring a backup like described in the topic before


## Other Attempts

These are some upgrade attempts to unbrick the printer .


### Compile New MCU Firmware

Compile the firmware and discover where the `mksclient` looks for the binary file when programming the ST32 MCU. Presumably `/home/mks/klipper.bin`.

Not tested, but MCU upgrade command is:
```
/home/mks/Desktop/myfile/others/mcu_update.sh
```

Though, firmware should be copied to `/root` and `/home/mks/klipper.bin` 

This should fix the problem, but I don't care for a new Klipper. <big>**So use the information on this section at your own risk!**</big>


### Update `moonraker` and `fluidd` Without Updating Klipper

The option is to upgrade only the Klipper web services, just to improve the web interface, using the `./kiauh/kiauh.sh` tool.  
Status: *TBD*

