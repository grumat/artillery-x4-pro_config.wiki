*This article describes replacement script code for the OrcaSlicer tool, that may improve your print quality*

# Printer Startup Code

Along the use of OrcaSlicer and my Sidewinder X4 printer I was never satisfied with the default startup code distributed on OrcaSlicer. I started from their concept and changed it over the months using the printer.

This article shares my configuration and tries to point out its advantages.


## Factory Default Initialization Code

This is the startup code of the SW X4 Pro:
```gcode
M104 S140
M190 S[first_layer_bed_temperature]
M109 S{temperature_vitrification[0]}
G28;
G1 X180 Y247 Z10 F5000
SET_KINEMATIC_POSITION Y=0
G1 Y11 F4000
G1 X180 F4000
G1 Z-1 F600 
G1 X230 F4000
G1 Y15 F4000
G1 X180 F4000
G92 E0
G1 Z10 F1200
G1 Y0 F5000
G1 E-1 F3000
M400
SET_KINEMATIC_POSITION Y=247
G92 E-1
M140 S[first_layer_bed_temperature];
M104 S[first_layer_temperature];
G1 X0 Y0.8 Z0.8 F18000
G92 E0
G1 X0 Y0.8 Z0.3 E8 F600
G92 E0
G1 X170 Y0.8 Z0.3 F1800.0 E17.0;draw line
G92 E0
G1 X170 Y0 Z0.3 F1800.0 E0.08;draw line
G92 E0
G1 X70 Y0 Z0.3 F1800.0 E10.0;draw line
G92 E0
G1 X70 Y1.6 Z0.3 F1800.0 E0.16;draw line
G92 E0
G1 X150 Y1.6 Z0.3 F1800.0 E8;draw line
G92 E0
G1 X150 Y0 Z0.3 F1800.0 E0.16;draw line
G92 E0
G1 E-1 Z5 F18000
G92 E0
```

*SW4 Plus is similar except for the different coordinates.*


## Problems I have Found

In summary these are the problems I have found:
- **Purge Line:** The firmware supplied purge line is easier to remove.
- **Nozzle Wipe:** The firmware supplied nozzle wipe is more effective.
- **Use of Vitrification Temperature:** This is an error that harms the quality of the nozzle wipe.
- **Bed Mesh is Not Used:** This is an important feature.
- **No Support for Filament Offset:** Still a missing feature on current slicers but filaments like PLA needs a slightly lower offset.

## My Proposed Initialization Code

Below you find my initialization code, far more simple but still powerful:

```gcode
M104 S140
M190 S[first_layer_bed_temperature]
M109 S{nozzle_temperature_range_low[0]}
G28;
SET_GCODE_OFFSET Z=0; Reset Z-offset
NOZZLE_WIPE
M140 S[first_layer_bed_temperature];
M109 S[first_layer_temperature];
DRAW_LINE
BED_MESH_PROFILE LOAD=default
```

To summarize, I will describe only what changes:
- Instead of `temperature_vitrification` I use `nozzle_temperature_range_low`, which is a temperature where the filament is melted.
- Since filament may change offset we just make sure that the offset is back to it's reset position.
- Use of the `NOZZLE_WIPE` macro that makes a really good cleaning.
- Use of the `DRAW_LINE` macro that produces a easy to remove filament purge.
- Use the `BED_MESH_PROFILE` macro to load your bed mesh

***Notice:*** *The control panel of your printer automatically loads the default bed mesh, when the printer start. This will generally work on the daily basis, but you will never be sure without a manual check. The proposal here is to provide a **controlled behavior** for your prints.*


## Important Advice

Very important to notice before applying this change:
- Ensure you have updated firmware, since Artillery made several changes for these macros
- You have to perform bed mesh calibration to your printer. The print may **fail** if you don't do so.


## Z-Offset Calibration

When performing Z-Offset calibration you **shall** follow these steps:
- Comment the line `BED_MESH_PROFILE LOAD=default` out, by adding a `;` at the start of the line.
- Use Fluidd web interface and make sure that bed mesh is cleared.  
  (newer Klipper firmware allows you to load/unload)
- Make your calibration using the method you are used to.
- Perform a new bed mesh calibration, only after you have a valid Z-offset.
- Reactivate the line you commented out.

<big>**If you don't follow this rules, you may get insane, since bed-mesh interferes directly the Z-offset level.**</big>

# Filament Start and Stop Code

I prefer to keep PETG filament as the reference "Z-Offset" standard, since it prefers to be laid down on the bed, while PLA wants to be slightly squished.

So calibration is done using PETG and when I add a PLA profile the following initialization code is added:


```gcode
; filament start gcode
SET_GCODE_OFFSET Z_ADJUST=-0.02 MOVE=1 ; PLA needs to be squished
```

And for the End/Stop Code:

```gcode
; filament end gcode
SET_GCODE_OFFSET Z_ADJUST=0 MOVE=1
```

