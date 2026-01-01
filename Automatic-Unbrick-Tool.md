# Automatic Unbrick Tool for Artillery SideWinder X4

This article describes the use of the automatic **Unbrick Tool**, designed to recover and optimize your printer's firmware.

## Download Link
The tool and its Python source code can be found on SourceForge:
- [Artillery SW-X4 Klipper Images - Unbrick Tool](https://sourceforge.net/projects/artillery-sw-x4-klipper-images/files/Unbrick/)

---

## Advice and Safety
I developed this tool as a last resort for when your printer stops responding. It also works on functioning printers to clean up superfluous files left behind by the original firmware developers and to fix issues found in system logs.

**What to expect:**
- **Disk Optimization:** All `.gcode` files and graphic thumbnails from previous jobs will be cleared to maximize free space.
- **Klipper Adjustments:** The tool can automatically tune several Klipper configurations for better performance.
- **Risk Notice:** While safe for most, this is considered **beta software**. Use it at your own risk. Ensure you have a way to reflash your eMMC (via USB or SD) in case of an unrecoverable error.

---

## Requirements
To use the tool, you will need:
- A PC running **Windows 10 or 11**.
- The printer's **IP Address** (accessible via your network).
- SSH access enabled (uses the default Artillery password).

---

## The Unbricking Process

### 1. Starting the Process
1. Turn on the printer and wait at least **2 minutes**.
2. Ensure no print is currently running, as the tool will stop essential Klipper services.
3. Verify network connectivity by opening the **Fluidd** interface in your browser.
4. Launch the tool. You will see the main interface:

![unbrick-open.jpg](images/unbrick-open.jpg)

Click **[Run]** to begin. The **[Help]** button will bring you back to this documentation.

### 2. Automated Fixing

![unbrick-run.jpg](images/unbrick-run.jpg)

The tool performs its tasks automatically. It will display the current progress and available disk space. 

> **Note:** The 8GB eMMC included with the printer fills up quickly. If it reaches 100%, the system will fail to boot. For a permanent solution, see the article on [Migrating to a 32GB eMMC](Migrating-to-a-32GB-eMMC).

### 3. Completion and Reboot
Once finished, the tool will automatically restart your printer. Because the tool triggers a filesystem check (`fsck`), the first reboot may take **significantly longer than usual**. Please be patient and do not power off the device.

![unbrick-reboot.jpg](images/unbrick-reboot.jpg)

---

## Feature Guide

### IP Address and Printer Model
- **Printer IP:** Enter the address found in your printer’s network menu. Note: If you have changed the default SSH password, the tool will not be able to connect.
- **Model Selection:** Carefully choose between the **SideWinder X4 Pro** and **X4 Plus**. These models have different physical dimensions and motor settings; selecting the wrong one can cause hardware errors.

### Optimizing Disk Space
This cleans the 8GB eMMC by removing:
- **Old G-code & Thumbnails:** Clears `/home/mks/gcode_files/` and `.thumbs`.
- **System Logs:** Deletes accumulated logs, including the `debug_log.txt` which can grow indefinitely and cause system collapse.
- **Clutter:** Removes leftover developer files (`.bash_history`, `.gitconfig`, and various `.deb` update files).

### File Permission Fixes
Corrects subtle permission errors (often visible via `dmesg`) that can interfere with the Klipper environment or system logging. It also ensures the `mks` user properly owns all files in the home directory.

### Partition Resize Bug
Fixes a known issue where the **X4 Plus** displays a "disk partition resizing" warning in the logs by disabling the `armbian-resize-filesystem` service if it's stuck.

---

## Klipper Configuration Adjustments

### Reset to Factory Defaults
Restores your `printer.cfg` to the original factory state. 
- **Settings Only:** Keeps calibration data (Z-offset, etc.).
- **Full Reset:** Clears settings and calibration. Use this only as a last resort.

### Critical Hardware Settings
The tool verifies and corrects model-specific settings in `printer.cfg`, including:
- **Stepper Limits:** Corrects `position_max` and `mesh_max` for the Pro vs. Plus.
- **Y-Axis Direction:** Fixes issues where the Y-axis might move in the wrong direction.
- **Homing Macros:** Ensures homing and nozzle wipe macros match your specific hardware.

### Motor Current & Acceleration
- **Z-Axis Hold Current:** Standardized to **800mA** (Plus) or **900mA** (Pro) to prevent the gantry from slipping.
- **Extruder Acceleration:** Reduced to **6000** to prevent motor overheating and "heat creep" clogs.
- **Extruder Run Current:** We recommend **900mA** as a balanced setting to reduce heat while maintaining high-speed flow.

### Probing and Bed Leveling
- **Distance Sensor Offset:** Corrects the X/Y probe offsets. Note: If you have physically rotated your sensor 180°, select the **"180° Mount"** option.
- **Manual Bed Leveling:** Adds the `[screws_tilt_adjust]` section, enabling a "BED_SCREWS_ADJUST" button in Fluidd to help you level the bed perfectly using the adjustment knobs.
- **Precision Sampling:** Increases the number of Z-probes and lowers the speed for more consistent first layers.

### Fan Control Improvements
- **Clarification:** Renames "Fan 0" to **Heat Break Fan** and "Fan 2" to **Mainboard Fan**.
- **Smart Cooling:** Changes the Mainboard Fan to a `controller_fan`. It will now run whenever the **stepper drivers** are active, preventing driver overheating during long homing or manual movement sessions.
- **Noise Reduction:** Allows you to reduce fan speeds to 90% or 85% for quieter operation (recommended only if you aren't printing at extreme temperatures).

### Advanced Macros
- **Exclude Object:** Enables the ability to cancel one specific part of a multi-part print without stopping the whole job.
- **M600 (Filament Change):** Adds full support for filament swaps, including beeper alerts.
- **Pause Behavior (Grumat):** An improved pause macro that homes the X-axis and moves the nozzle away from the print to prevent filament oozing from ruining the model.

---

## Final Steps
Before finishing, the tool performs a **TRIM** on the eMMC storage. This is like "defragmenting" for SSDs; it cleans up deleted data markers to ensure the storage remains fast and reliable.

**Important:** After clicking finish, wait for the printer to fully reboot. If the screen remains dark for a few minutes, **do not panic**; the system is likely performing a filesystem repair.


# Appendix


This appendix provides a quick reference to the internal wiki topics mentioned throughout the documentation, correlating each specific tool step or feature with its detailed guide.

## Documentation Reference Table

| **Tool Step / Feature** | **Related Wiki Topic Link** |
| --- | --- |
| Checking/Fixing Disk Space | [Migrating to a 32GB eMMC](Migrating-to-a-32GB-eMMC) |
| Obtaining Printer IP Address | [Fluidd Access](Fluidd-Access) |
| Input Pin Polarity (Z-Probe) | [Continuation: The Professional Upgrade (Panasonic-GX-H12A)](Continuation-‐-The-Professional-Upgrade-(Panasonic-GX‐H12A)) |
| Distance Sensor Offset (Z-Probe) | [The Inductive Z‐Probe](The-Inductive-Z‐Probe) |
| Manual Bed Leveling | [Adjusting Bed Level Screws](Adjusting-Bed-Level-Screws) |
| Enhanced Mainboard Fan Control | [Smarter Mainboard Fan Controller](Smarter-Mainboard-Fan-Controller) |
| Adjust Mainboard Fan Speed | [Fan Noise Reduction](Fan-Noise-Reduction) |
| Mainboard Cooling Optimization | [Fan Duct to Improve Stepper Drivers Cooling](Fan-Duct-to-Improve-Stepper-Drivers-Cooling) |
| General Noise Reduction | [Noise Reduction Modifications](Noise-Reduction-Modifications) |
| Host & MCU Temperature Monitoring | [Temperatures for Host and MCU](Temperatures-for-Host-and-MCU) |
| Nozzle Wipe Settings | [Nozzle Wipe and Purge Line Fix](Nozzle-Wipe-and-Purge-Line-Fix) |
| Purge Line Settings | [Nozzle Wipe and Purge Line Fix](Nozzle-Wipe-and-Purge-Line-Fix) |
| Pause Macro (Grumat version) | [X Homing For Pause](X-Homing-For-Pause) |
| Trim eMMC Storage | [Migrating to a 32GB eMMC](Migrating-to-a-32GB-eMMC) |

