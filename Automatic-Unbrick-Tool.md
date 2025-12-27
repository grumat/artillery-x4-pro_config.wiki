This article describes the use of the automatic *unbrick* tool developed by me.


# Download Link

The tool can be found on my Sourceforge repository in the following area: 
- [https://sourceforge.net/projects/artillery-sw-x4-klipper-images/files/Unbrick/](https://sourceforge.net/projects/artillery-sw-x4-klipper-images/files/Unbrick/)

> Note that the Python source code is available on the repository.


## Advice

I developed the tool as a last resort when your printer stops responding. Theoretically it also works on a normal printer and will fix and clean all oblivious files forgotten by the original firmware developers.  
I also evaluated log messages and fixed issues found on them.

After the execution, **all gcode files** and **graphic miniatures** will be cleaned from your previous print jobs and free space will be at its optimum stand, even better than on the original firmware.

As a bonus, the tool is able to adjust a series of Klipper configuration.

It should be OK to use it on a working printer to optimize space, but at your own risk. Consider the software as a *beta stage*. If you have ways to reflash your eMMC in case of an unrecoverable situation then you should have no fear.

I do not profit from this tool, and you are getting it free and the use means you are accepting the risks. But if you need help use the sf.net or github.com to post issues.


# Requirements

To unbrick a printer, the following requirements are needed:
- Download the tool on the provided link
- A Windows 10/11 Compatible PC
- IP address for the SSH access of the printer


# Unbricking a Printer

Usually a bricked printer does not open the display if it encounters an issue. The following topics will describe the process.


## Starting the Process

Turn your printer on and wait at least 2 minutes before starting. Usually a bricked printer still have Linux access on the terminal and the tool will use this way to fix issues that are known to me. Also make sure there is not printing ongoing, since this tool stops essential services from the Klipper installation. 

You have to make sure the printer is accessible in your network. The easiest way is to open the *ffluid* interface.

Now double click the tool and the following image should be displayed:

![unbrick-open.jpg](images/unbrick-open.jpg)

This lists all operations that can be performed on your printer. Later I will cover all these options in detail.

A **[Help]** button is available, that opens this text you are reading.

To start click the **[Run]** button.


## Fixing Issues

The process is automated and does not require user intervention. The tool shows the progress like this:

![unbrick-run.jpg](images/unbrick-run.jpg)

Please note that the tool displays the available disk space. This is the major source of problems, since a 8GB card is not too much and if it fills up then nothing really works.

> *I discuss steps to upgrade your printer to 32GB in the* [Migrating to a 32GB eMMC](Migrating-to-a-32GB-eMMC) *article.*


## Rebooting Printer

After a couple of minutes, the process ends and the tool restarts your printer automatically. Is not uncommon that during the boot an automatic *check disk* happens issued by the Linux OS. So the reboot time can be **very long**.

![unbrick-reboot.jpg](images/unbrick-reboot.jpg)



# Help Guide

The main issue handled by this program is related to disk space and as a bonus you can also adjust many Klipper options, by just clicking some control boxes.

The tool present all running activities in a graphical way, but many of them are related to taking control of the environment.  
The next topics describes in order the activities that the tool executes on your device.

> *In general one can use the PuTTY terminal and repeat the instructions described next and perform the activities in a manual fashion.*


## IP Address and Printer Model

At the top of the configuration dialog you have to specify the IP address and the printer model you are connecting.

Please get the IP address from the printer control panel and type it in the corresponding field. I wrote an article on how to obtain this information here: [Fluidd Access](Fluidd-Access).

### Printer IP Address

**What to do:** Enter the **IP address** displayed in your printer's **network setup menu**. This tool uses **SSH** to connect to your printer, using Artillery's **default password**.

**Important Note:** If you've changed the **SSH password** from the factory default, this tool **won't be able to connect**. You'll need to reset the password or enter it manually if supported.


### Select Your Printer Model

**Why this matters:** The **Sidewinder X4 Pro** and **X4 Plus** have **different hardware**. Choosing the wrong model can cause serious printing issues.

**What to do:**

This tool is restricted to one of the following printer models:
- Artillery SideWinder 4 Pro
- Artillery SideWinder 4 Plus

- **Double-check** your printer model before selecting.
- If you make a mistake, simply run this tool again with the correct model.

**Warning:** Using the wrong setting may lead to failed prints or other problems. Always verify your selection!


## Check if Artillery Sidewinder X4 Printer Connected

You cannot disable this step. For your safety, the tool will try to identify some particularities and abort if a non-Artillery printer is detected.


## Initial Disk Space

A step called **Reading initial disk space** retrieves how much disk space you have available. This information will be tracked so that you receive the total recovered space after the execution finishes.

For this, the tool calls the following command:

```sh
df -k
```

*Lines for the mount point `/` and `/boot` are collected. Summing them up you have the approximate card size.*


## Stopping Services

The next 4 tasks are called **Stopping User Interface Service**, **Stopping WebCam Service**, **Stopping Moonraker Service** and **Stopping Klipper Service**. These are important services running on the printer that are stopped so that they don't interfere with the activities done by this tool.

These are the terminal commands that are issued in the background:
```sh
systemctl stop makerbase-client
systemctl stop makerbase-webcam
systemctl stop moonraker
systemctl stop klipper
```


## Optimizing Disk Space

**What it does:** This tool cleans up unnecessary files, such as:

- Old print files and thumbnails
- Leftover developer files that Artillery forgot to remove

**Why use it?** Your printer's **8GB eMMC disk** has limited space. If the system runs out of space, your printer may fail to boot or function properly.

**Recommendation:** Enable this option regularly to free up space and keep your printer running smoothly.

When this option is turned on a series of step are done, described in details in the next subtopics.


### Erasing .gcode files

After many print hours a printer tends to accumulate lots of `.gcode` files. The tool collects them and deletes individually, so that they are formally logged. But the equivalent fast way to do this using the terminal is:

```sh
rm /home/mks/gcode_files/*
```


### Erasing miniature files

The following command is used to erase all miniature files (those displayed on the display panel):

```sh
rm /home/mks/simage_space/*
rm -rf /home/mks/gcode_files/.thumbs/*
rm -rf /home/mks/Videos/*
```


### Erasing old configuration files

For these files the following file set is erased:

```sh
rm /home/mks/klipper_config/.moonraker.conf.bkp
rm /home/mks/klipper_config/printer-2*.cfg
```


### Erasing log files

The following command is used to erase existing log files:

```sh
rm /home/mks/klipper_logs/timelapse/*
rm /home/mks/klipper_logs/*
rm /home/mks/Desktop/myfile/ws/debug_log.txt
```

Note that the last file is never rotated and seems to be produced by the Graphical display service. This increases forever until the system collapses.


### Erasing clutter files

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


**What it does:** Some files on your printer's factory installation may have incorrect permissions. While most of these issues are harmless, they can occasionally cause problems.

**Why use this tool?** This tool checks and corrects file permissions to ensure:

- The **Klipper environment** can access all necessary files.
- Your printer runs smoothly without permission-related errors.

**When to use it:** Run this tool if you notice unexpected errors or after a fresh installation. It's safe and won't make unnecessary changes.

The details of this option is described below.


### File Permission for booting

The first issue is quite subtle and you discover in case you inspect boot log using `dmesg`. You will see that some file permission complains exists. These command fixes them:

```sh
chmod a-x /usr/lib/systemd/system/systemd-journald.service.d/override.conf
chmod a-x /lib/systemd/system/armbian-ramlog.service
chmod a-x /lib/systemd/system/armbian-zram-config.service
chmod a-x /lib/systemd/system/armbian-hardware-optimize.service
chmod a-x /lib/systemd/system/armbian-hardware-monitor.service
chmod a-x /etc/systemd/system/logrotate.service
chmod a-x /lib/systemd/system/bootsplash-hide-when-booted.service
```

### Home Folder Permissions

In Linux, if some file of the home folder does not belong to the user, strange things may happen depending on the file use.

the following list of files is erase, one by one:

```sh
find /home/mks/ -not -user mks -not -group mks
```

Two files of this list are exceptions, because of the way the firmware was implemented on these devices, which are files matching the following patterns:
- `/home/mks/klipper_logs/moonraker-obico.*`
- `/home/mks/Desktop/myfile/ws/yuntu_plr*`


## Fix for card resize bug

**What it does:** The **Artillery Sidewinder X4 Plus** sometimes shows a warning in the system log about disk partition resizing. This is a known issue, but it's mostly harmless — it only affects performance slightly.

**Why use this tool?** This tool checks if the problem exists on your printer and applies a fix if needed. It's safe to run and won't make changes unless the issue is detected.

**When to use it:** Enable this tool if you see disk resize warnings in your logs or want to ensure optimal performance.

When the problem is detected, the command used to fix this issue is:

```sh
systemctl disable armbian-resize-filesystem
```


## Printer Configuration

The first part of the activities finishes now and a new set of operation starts that enables many customizations to your printer configuration.


### Configuration Backup

THe tool makes a backup of the configuration file, just in case of a disaster recovery. I really spent much time on this part of the tool so that it works without errors, but in a case not covered by my tests, you can manually recover your initial state by copying its contents back to the `printer.cfg` file of your printer. 


### Reset Printer Configuration

**What it does:** This option lets you restore your printer's configuration file to **factory defaults**.

**When to use it:**

- **Usually, you don't need this.** The tool only adjusts specific settings, so a full reset is rarely required.
- **Enable it only if** the tool fails to fix your Klipper configuration issues.

**Your choices:**

- **Reset settings only:** Keeps your calibration data intact.
- **Reset settings and calibration:** Use this if your printer is behaving unpredictably.

**Recommendation:** Start with the default (no reset). Only use this option as a last resort.


### Validate Printer Configuration

You cannot disable this step. This step will check if the configuration file contains a minimal set of options required to run Klipper. In the case your configuration is damaged, the printer cannot even start normally and it does not make sense to edit a damaged configuration file.

**Important:** If this step fails you have to reset your configuration to factory default.


### Fix Printer Model Settings

**What it does:** This tool checks your printer's current settings and automatically corrects any mismatches with the selected printer model (e.g., **Sidewinder X4 Pro** or **X4 Plus**).

**Why use it?** It ensures that critical **Klipper settings** are properly configured for your specific printer model. This may include:

- Stepper motor settings
- Printer homing behavior
- Bed mesh configuration
- Custom macros

**When to use it:** Run this tool if you've changed your printer model in the control panel (it is a hidden button) or if you suspect settings are incorrect (Y axis going in the wrong direction).

Following keys in your `printer.cfg` are verified and corrected as necessary:

```ini
[stepper_x]
position_max = 250		# 310
...
[stepper_y]
dir_pin = PB6			# !PB6
position_min = 0		# -10
position_endstop = 0	# -10
position_max = 250		# 310
...
[stepper_z]
position_max = 260		# 405
...
[homing_override]
gcode:
...
[bed_mesh]
mesh_max = 220,220		# 290,290
...
[gcode_macro G29]
gcode:
...
[gcode_macro nozzle_wipe]
gcode:
...
[gcode_macro draw_line]
gcode:
...
[gcode_macro draw_line_only]
gcode:
...
[gcode_macro move_to_point_0]
gcode:
...
[gcode_macro move_to_point_1]
gcode:
...
[gcode_macro move_to_point_2]
gcode:
...
[gcode_macro move_to_point_3]
gcode:
...
[gcode_macro move_to_point_4]	# Plus only
gcode:
...
[gcode_macro move_to_point_5]	# Plus only
gcode:
...
[gcode_macro move_to_point_6]	# Plus only
gcode:
...
```

**Important:** If changes on that routine happens the tool will reset your calibration data, since they are critical to the physical dimensions of the device. A complete recalibration of Z-offset, PID and bed mesh should be done.


### Enable Exclude Object

**What it does:** Turns on Klipper's **"Exclude Object"** feature, allowing you to **cancel individual objects** during a multi-object print.

**How it works:**

- Pause your print, select the object(s) to exclude, and resume — Klipper will skip them.

**Important:** This feature **only works** if your slicer is configured to support it. Check your slicer's settings for "Exclude Object" or "Cancel Objects" options. There are many tutorials online describing this feature.

Following key is added to your `printer.cfg`:

```ini
[exclude_object]
```


### Z-Axis Stepper Motor Hold Current

**What it does:** This setting determines how much power the Z-axis motors use to hold their position when the printer is idle.

**Available options:**

- **800mA** (recommended for most users)
- **900mA** (only if you notice the Z-axis slipping or losing position)

**Factory defaults:**

- **X4-Plus:** 800mA
- **X4-Pro:** 900mA

**Note:**The **X4-Plus** has more weight to hold, so the factory default of **800mA** might seem low compared to the **X4-Pro**. However, 800mA is usually sufficient unless you experience issues.

Following key is checked and fixed on your `printer.cfg`:

```ini
[tmc2209 stepper_z]
hold_current = 0.8		# 0.9
...
```


### Extruder Acceleration Limit

**Why it matters:** This setting controls how quickly the extruder motor speeds up or slows down. Older firmware versions used higher acceleration, but newer versions have reduced it.

**What you need to know:**

- **Higher acceleration** can cause the extruder motor to heat up more.
- **Too much heat** may soften the filament inside the extruder, increasing the risk of clogs.

**Recommendation:** Unless you're experiencing issues, stick with the default or lower acceleration setting to keep temperatures stable.

Following key is checked and fixed on your `printer.cfg`:

```ini
[extruder]
max_extrude_only_accel = 6000	# 7000, 8000
...
```


### Extruder Motor Current Settings

The **Sidewinder X4-Plus** and **X4-Pro** use the same extruder, but their factory settings for motor current differ. This inconsistency might be an oversight. Here's what you need to know:

- **X4-Plus:** 800mA (factory setting)
- **Common recommendation:** 900mA
- **X4-Pro:** 1000mA (factory setting)

**What does this mean for you?**

- **Higher current (e.g., 1000mA):**
    - The extruder motor runs hotter, which *may* increase the risk of clogs.
    - Can improve filament flow for faster prints.
- **Lower current (e.g., 800mA):**
    - Motor stays cooler, reducing clog risk.
    - May limit maximum print speed.

**Recommendation:** If you're unsure, start with **900mA** — a balanced setting for most users. Adjust based on your printing needs and monitor for overheating or clogs.

Following key is checked and fixed on your `printer.cfg`:

```ini
[tmc2209 extruder]
run_current = 0.8	# 0.9, 1.0
...
```


### Distance Sensor Offset

**What it does:** Adjusts the **probe offset** to correct inconsistencies in the factory settings.

**Important Note:** Artillery mounts the sensor **backwards** compared to the manufacturer's recommendations. For best results, we recommend modifying the sensor's orientation to match the official data sheet.

**If you've already done this mod:** Select the **"180° Mount"** option.

**Need help?** The article [The Inductive Z‐Probe](The-Inductive-Z‐Probe) of my Wiki contains:

- Test procedures
- Step-by-step guides
- Links to the official data sheet

Following key is checked and fixed on your `printer.cfg`:

```ini
[probe]
x_offset = -17		# -18
y_offset = 17		# 14
...
```


### Improve Z-Offset Sampling

**What it does:** Enhances the accuracy of your **Z-offset** by using:

- Slower sampling speeds
- More samples for better precision

**Why use it?** A more accurate Z-offset reduces errors and helps ensure a **consistent first layer** for your prints — regardless of your distance sensor's orientation.

Following key is checked and fixed on your `printer.cfg`:

```ini
[probe]
speed = 10.0				# 3.0
lift_speed = 12.0			# Disabled for factory default
samples = 2					# 4
samples_result = average	# median
...
```


### Improve Z-Offset Validation

**What it does:** Makes Z-offset calibration **stricter** by reducing the allowed error margin for sampled data. This ensures only the most precise measurements are accepted.

**Result:** More reliable Z-offset and bed mesh calibration, leading to better first layers.

**Important:** If your printer **hasn't been modified**, enabling this option may cause calibration errors or failures. Use only if your printer is properly tuned.

Following key is checked and fixed on your `printer.cfg`:

```ini
[probe]
samples_tolerance = 0.03		# 0.028
samples_tolerance_retries = 3	# 5
...
```


### Enable Manual Bed Leveling

**What it does:** Activates Klipper's **manual bed leveling tool**, which helps you adjust your print bed screws for a perfectly level surface.

**How it works:**

- A **"BED\_SCREWS\_ADJUST"** button will appear in the **Fluidd interface**.
- Follow the on-screen instructions or check online guides for step-by-step help.

**Note:** If you disable this option later, any existing screw adjustment settings in your configuration will **remain unchanged**.

**Need help?** The article [Adjusting Bed Level Screws](Adjusting-Bed-Level-Screws) of my Wiki covers these feature with more details.

Configuration for **SW X4 Pro**:

```ini
[screws_tilt_adjust]
screw1 = 60, 19
screw1_name = front left
screw2 = 230, 19
screw2_name = front right
screw3 = 230, 176
screw3_name = rear right
screw4 = 60, 176
screw4_name = rear left
screw_thread = CW-M4
```

Configuration for **SW X4 Plus**:

```ini
[screws_tilt_adjust]
screw1 = 170, 147
screw1_name = center
screw2 = 42, 17
screw2_name = front left
screw3 = 292, 17
screw3_name = front right
screw4 = 292, 147
screw4_name = center right
screw5 = 292, 277
screw5_name = rear right
screw6 = 42, 277
screw6_name = rear left
screw7 = 42, 147
screw7_name = center left
screw_thread = CW-M4
```


### Rename Fans for Clarity

**What it does:** Renames your printer's fans in the **Fluidd interface** for easier identification:

- **"Fan 0"** → **"Heat Break Cooling Fan"**
- **"Fan 2"** → **"Mainboard Fan"**

**Why use it?** Makes it simpler to control and monitor the right fan at a glance.

Following key is checked and fixed on your `printer.cfg`:

```ini
#fan for printed model FAN0
[heater_fan heatbreak_cooling_fan]
pin = PC7
shutdown_speed = 1
heater_temp = 45.0

#fan for printed model FAN2
[heater_fan mainboard_fan]
pin = PC9
shutdown_speed = 1
```


### Enhanced Mainboard Fan Control

**What's the issue?** The factory setting only turns on the **mainboard fan** when the **print nozzle** is active. While this works for basic printing, it ignores the fan's **real purpose**: cooling the **stepper motor drivers**.

**Why is this a problem?** If you move the printer a lot (e.g., homing, manual moves) **without heating the nozzle**, the stepper drivers can **overheat**, causing errors or shutdowns.

**What this option does:** The fan will now activate whenever **any** of these are active:

- Heat bed
- Print nozzle
- **Stepper drivers** (most critical!)

**Recommendation:** **Enable this option** to prevent overheating and improve reliability.

**Note:** If you've already customized this setting, the tool **won't override** your changes.

**Need help?** The [Smarter Mainboard Fan Controller](Smarter-Mainboard-Fan-Controller) article of my wiki describes this change with more details.

Following key is checked and fixed on your `printer.cfg`:

```ini
#fan for printed model FAN2
[controller_fan mainboard_fan]
pin = PC9
shutdown_speed = 1
idle_timeout = 180
heater = extruder,heater_bed
```


### Adjust Mainboard Fan Speed

**What it does:** Lets you **reduce the speed** of the mainboard fan to lower noise levels.

**Important Note:** The mainboard fan's primary job is to **cool the stepper motor drivers**, which can heat up during fast or intense movements. If cooling is insufficient, a driver may **overheat**, triggering thermal protection and stopping the affected axis.

**Recommendation:**

- If you want to reduce fan noise, consider installing a **fan duct** (available in my repository). This focuses airflow directly on the stepper drivers, allowing you to safely lower the fan speed.
- Only reduce fan speed if you've added extra cooling or are monitoring temperatures closely.

**Need help?** The  [Fan Noise Reduction](Fan-Noise-Reduction) article of my Wiki describes this modification with more details. The article [Fan Duct to Improve Stepper Drivers Cooling](Fan-Duct-to-Improve-Stepper-Drivers-Cooling) shows you how to make a mod to optimize mainboard cooling. The article [Noise Reduction Modifications](Noise-Reduction-Modifications) describes a definitive way to reduce noise by adding damping sheets used by the car industry to reduce overall noise. 

Following key is checked and fixed on your `printer.cfg`:

```ini
#fan for printed model FAN2
[controller_fan mainboard_fan]
fan_speed = 0.90		# 1.00, 0.95, 0.90, ...
cycle_time = 0.016
...
```


### Adjust Heat-Break Fan Speed

**What it does:** Lets you **reduce the speed** of the heat-break fan to lower noise levels.

**Key Considerations:**

- The heat-break fan **prevents filament from softening** near the hot-end entry, which can cause clogs if cooling is insufficient.
- The default speed is designed for **high-temperature printing** (above 250°C).

**Recommendation:**

- If you **rarely print above 250°C**, you can safely reduce the fan speed (e.g., to **90%**), which noticeably lowers noise without risking clogs.
- **Monitor your prints** after adjusting—if clogs occur, increase the fan speed.

**Note:** Artillery's newer print heads use a **smaller heat sink**, suggesting the original design may be overbuilt. This further supports reducing fan speed for most users.

Following key is checked and fixed on your `printer.cfg`:

```ini
#fan for printed model FAN0
[heater_fan heatbreak_cooling_fan]
fan_speed = 0.90		# 1.00, 0.95, 0.90, ...
cycle_time = 0.016
...
```


### Enable Host & MCU Temperature Monitoring

**What it does:** Activates temperature sensors for:

- **Host CPU** (your printer's main processor)
- **MCU drivers** (stepper motor controllers)

**Why use it?** If you use the **Fluidd interface**, this lets you **monitor temperatures** in real time—helping you spot overheating issues early.

**Note:** If these sensors are already enabled, this option **won't change** your existing settings.

**Need help?** Please read the [Temperatures for Host and MCU](Temperatures-for-Host-and-MCU) article on my Wiki.

Following key is checked and fixed on your `printer.cfg`:

```ini
# shows temperatures of the STM32F402
[temperature_sensor mcu_temp]
sensor_type: temperature_mcu
sensor_mcu: mcu
min_temp: 0
max_temp: 100

# shows temperatures of the Rockchip RK3328
[temperature_sensor rpi_cpu]
sensor_type: temperature_host
min_temp: 0
max_temp: 100
```


### Nozzle Wipe Settings

**What it does:** Controls how the nozzle is cleaned between prints. Artillery offers **two versions** of this macro:

- **Legacy version:** Multiple slow wipes—can wear out the wipe pad faster.
- **New version:** Fewer, faster wipes—reduces pad wear but cleans efficiently.

**Note:** Changing this setting **only affects prints** if your slicer is configured to use the nozzle wipe feature. If your slicer doesn't trigger it, you won't see a difference.

**Need help?** See the [Nozzle Wipe and Purge Line Fix](Nozzle-Wipe-and-Purge-Line-Fix) article for details on this modification.

Following key is checked and fixed on your `printer.cfg`:

```ini
[gcode_macro nozzle_wipe]
gcode:
...
```


### Purge Line Settings

**What it does:** Controls how the **purge line** is printed before your model starts. Artillery offers **two versions**, plus an improved option:

- **Legacy version:** Prints **stacked lines**—can stick too well to the bed.
- **New version:** Prints a **single, easy-to-remove line**.
- **"Grumat" version:** Adjusts for retraction to **prevent under-extrusion** at the start of your print.

**Note:** This setting **only applies** if your slicer is configured to use a purge line. If your slicer doesn't trigger it, you won't see any changes.

**Need help?** See the [Nozzle Wipe and Purge Line Fix](Nozzle-Wipe-and-Purge-Line-Fix) article for details on this modification.

Following key is checked and fixed on your `printer.cfg`:

```ini
[gcode_macro draw_line_only]
gcode:
...
[gcode_macro draw_line]
gcode:
...
```


### Enable Filament Change (M600 Support)

**What it does:** Adds support for the **M600 filament change** feature, including:

- **Beeper configuration** (for audio alerts)
- **M300 macro** (Play Tone)
- **M600 macro** (Filament Change)
- **T600 macro** (Artillery's custom "Resume Print" command)

**Why use it?** Lets you **pause prints, swap filament**, and resume seamlessly — ideal for multi-color or multi-material prints.

**Note:** The **"Grumat" version** includes the same functionality but follows **best practices** for cleaner, more maintainable code.

Following key is checked and fixed on your `printer.cfg`:

```ini
[output_pin BEEPER_pin]
pin: PA2
...
[gcode_macro M300]
description: Play reminder tone
...
[gcode_macro M600]
gcode:
...
[gcode_macro T600]
variable_zhop: 0
...
```


### Pause Macro Settings

**What it does:** Controls how your printer behaves when a print job is paused — whether manually or due to an issue (e.g., filament change or power loss).

**Available Options:**

- **Do Not Change:** Keeps your current pause macro.
- **Legacy:** Uses Artillery's original pause macro.
- **New:** Uses Artillery's updated pause macro, with support for **M600 filament change** parameters.
- **Grumat (Custom):** Based on Artillery's new macro, but **adds filament sensor support**. If filament runs out, it:
    - Homes the print head.
    - Moves the printed object away to avoid purging filament over it.

**Recommendation:** Choose **"Grumat"** for the most reliable pause behavior, especially if you use a filament sensor or frequently change filament mid-print.

**Need help?** The article [X Homing For Pause](X-Homing-For-Pause) describes this change in details.

Following key is checked and fixed on your `printer.cfg`:

```ini
[gcode_macro PAUSE]
rename_existing: BASE_PAUSE
gcode:
...
```


### Save Configuration

In the case your configuration has changed, this option will store it back on the printer. 

The steps are done in the following way:
- Configuration is saved on your local PC
- In your printer, a backup of the current configuration is done.
- The local PC file is copied to the printer with a temporary name.
- A file copy is done to overwrite the current configuration.
- File permission is granted for the `mks` user.
- The temporary copy is removed

> Note that this procedure seems complicated, but it considers transmission the operation having more risk. So it does ot overwrite or erase the configuration while file transmission happens and later when this finishes, applies the change.



## Final Steps

After all these operations were made the software recovers the initial state of the printer so that all functionality is reestablished.


### Trim eMMC Storage

**What it does:** Your printer uses an **8GB (or optional 32GB) eMMC** to store the operating system, Klipper, and your print files. Over time, deleted files leave behind "garbage" data, which can slow down the system.

**Why use this tool?**

- **eMMC memory** doesn't automatically clean up deleted files right away.
- Running **TRIM** removes this leftover data, keeping your printer's storage **fast and reliable**.

**When to use it:** Run this tool occasionally to maintain performance, especially if your printer feels sluggish.

**Need Help?** The article [Migrating to a 32GB eMMC](Migrating-to-a-32GB-eMMC) describes the steps required to replace your original eMMC by a much larger 32GB eMMC.


### Reading final disk space

Before restarting services we get free space again, so that the user can have a picture of how much space was obtained:

```sh
df -k
```


### Enabling User Interface Service

It is rare, but if a printer service get unregistered then the printer will fail to start. This command ensures that the user panel service is scheduled to be started on every boot.

```sh
systemctl enable makerbase-client
```

### Enabling WebCam Service

It is rare, but if a printer service get unregistered then the printer will fail to start. This command ensures that the WebCam service is scheduled to be started on every boot.

```sh
systemctl enable makerbase-webcam
```

### Enabling Moonraker Service

It is rare, but if a printer service get unregistered then the printer will fail to start. This command ensures that the Moonraker service is scheduled to be started on every boot.

```sh
systemctl enable moonraker
```

### Enabling Klipper Service

It is rare, but if a printer service get unregistered then the printer will fail to start. This command ensures that the Klipper service is scheduled to be started on every boot.

```sh
systemctl enable klipper
```


### Starting Moonraker Service

This is just a formality, since we will reboot the printer next:

```sh
systemctl start moonraker
```


### Starting WebCam Service

This is just a formality, since we will reboot the printer next:

```sh
systemctl start makerbase-webcam
```


### Starting User Interface Service

This is just a formality, since we will reboot the printer next:

```sh
systemctl start makerbase-client
```


## Rebooting

If everything works fine, a fresh reboot is performed, so we make sure that file system check runs (aka `fsck`). This is registered on the `/boot/extlinux/extlinux.conf` to be performed on every reboot.

```sh
reboot
```

**Attention:** The printer will need a long time for this reboot. More than usual. Please be patient.
