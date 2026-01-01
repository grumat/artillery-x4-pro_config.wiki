# Summary

The **Machine start G-code** script of the Orca slicer contains a set of issues, that I cover in details on the **Background section** at the end of this article.

To fix these problems, you should edit the Artillery Machine Profile, on the **Machine G-Code** tab - **Machine start G-Code** and replace the third line `S{temperature_vitrification[0]}` by `S{nozzle_temperature_range_low[0]}`


Open the printer profile:

<img src="images/edit-orca-profile-fs8.png" width="100%">


Modify the profile according to my previous instructions:

![modify-orca-profile-fs8.png](images/modify-orca-profile-fs8.png)

Click on the **Save current machine** button. Because you are editing a system profile, you have to add your custom profile name, like in the example below:

![new-machine-profile-fs8.png](images/new-machine-profile-fs8.png)

This is enough to fix the issue. Just remember to select this profile instead of the system profile.

Here is the complete contents (**for X4-Pro only!!!**):

```
M104 S140
M190 S[first_layer_bed_temperature]
M109 S{nozzle_temperature_range_low[0]}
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

> I reviewed the `X4 Plus` configuration and the problem also exists there. In this case you should modify the 3rd line only. The complete contents listed here refer to the 240x240 bed size and will fail on a model with a bigger heat bed.


# Background

This is the original script provided by Orca Slicer:

```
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

I reformatted and commented it below:

```sh
# Sets extruder temperature target to 140, but does not wait
M104 S140
# Sets the the Heat Bed Temperature to the "Bed Temperature - First Layer" value 
# provided in the filament settings dialog
M190 S[first_layer_bed_temperature]
# Sets the extruder to the "Softening Temperature" provided in the filament settings 
# dialog and wait
M109 S{temperature_vitrification[0]}
# Moves kinematics to the origin position (moves to the center of the head bed and 
# performs the Z distance calibration)
G28
# Moves to the back of the bed level, where the nozzle cleaner is mounted
G1 X180 Y247 Z10 F5000
# Set current position as the origin for axis Z (this is because the commands coming 
# below are relative moves)
SET_KINEMATIC_POSITION Y=0
# Moves heat bed
G1 Y11 F4000
# Repeats X coordinate, which makes sure the X motion has happened (a motion on an 
# axis can start when the previous has completed)
G1 X180 F4000
# Gantry down
G1 Z-1 F600 
# Wipe to the right
G1 X230 F4000
# Move table again to use other portion of the wipe area
G1 Y15 F4000
# Wipe to the left
G1 X180 F4000
# Dummy extruder
G92 E0
# Gantry up
G1 Z10 F1200
# Move table back before starting to wipe
G1 Y0 F5000
# Retract
G1 E-1 F3000
# Wait for current moves to finish
M400
# Removes the Y offset established before
SET_KINEMATIC_POSITION Y=247
# Retract
G92 E-1
# Sets the Bed temperature (redundant?)
M140 S[first_layer_bed_temperature];
# Sets extruder to the temperature found in "Nozzle - First Layer" value provided 
# in the filament settings dialog
M104 S[first_layer_temperature];
# Move to test area on the left/bottom of the PEI sheet
# The following line moves will do the following pattern:
#                        />>>>>>>>>>>>>>>>>>>>>>>>>>>\           [third line]
# >>>>>>>>>>>>>>>>>>>>>>>:>>>>>>>>>>>>>>>>>>>>>>>>>>>:>>>>>\     [first line]
#                        \<<<<<<<<<<<<<<<<<<<<<<<<<<<:<<<<</     [second line]
#                                                    :
#                                               [fourth line]
G1 X0 Y0.8 Z0.8 F18000
# Stop Extruder
G92 E0
# Wipe to the right, while extruding material and moving slightly down
G1 X0 Y0.8 Z0.3 E8 F600
# Wait for extruder motion to complete
G92 E0
# Wipe to the right, while extruding material
G1 X170 Y0.8 Z0.3 F1800.0 E17.0;draw line
# Wait for extruder motion to complete
G92 E0
# Move bed so that new line does not overlaps
G1 X170 Y0 Z0.3 F1800.0 E0.08;draw line
# Wait for motion to complete
G92 E0
# Move to the left, a shorter line
G1 X70 Y0 Z0.3 F1800.0 E10.0;draw line
# Wait for motion to complete
G92 E0
# Move bed, now to the other side of the initial line
G1 X70 Y1.6 Z0.3 F1800.0 E0.16;draw line
# Wait for motion to complete
G92 E0
# Move to the left, still short line
G1 X150 Y1.6 Z0.3 F1800.0 E8;draw line
# Wait for motion to complete
G92 E0
# Trace a short line to Y origin
G1 X150 Y0 Z0.3 F1800.0 E0.16;draw line
# Wait for motion to complete
G92 E0
# Retract and gantry up
G1 E-1 Z5 F18000
# Wait for motion to complete
G92 E0
```

There are of couple of comments and issues in respect of this script:
- First two commands are OK, which puts the nozzle still on a low temperature, but high enough to start the heating and wait for the lengthy bed temperature.
- The third command `M109` is completely wrong:
    - IMHO, this parameter is completely wrong.
    - According to Orca Slicer source code, the associated tooltip is:  
      The material softens at this temperature, so when the bed temperature is equal to or greater than it, it's highly recommended to open the front door and/or remove the upper glass to avoid clogging.
    - So, this is also known as *vitrification temperature* of the plastic. When choosing the softening temperature for the extruder, the plastic is still in a *quasi-solid state*, which is not adequate for the nozzle cleanup that comes next.
    - When looking for the temperature graph you will notice that the nozzle cools down, since the `G28` takes time enough to cause it.
- Right after `G28`, there comes the nozzle wipe, but with too lower temperature, meaning, this has barely an effect. 
- After wiping the nozzle it sets the correct temperature and starts to draw a purge line, which cannot work, because nozzle is not hot enough. I fear that this also forces filament, which will get *milled* by the extruder and possibly cause initial flow variations.
