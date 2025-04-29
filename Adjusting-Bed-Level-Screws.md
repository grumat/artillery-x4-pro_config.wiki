This article describes a semi-automated way to calibrate the screws for the Artillery Sidewinder X4 Pro (not S1).

# Background Information

The SW-X4 Pro and Plus have the possibility to adjust the bed tilt through the 4 screws that levels the bed.  
In recent series, this feature is not present, and all levelling is compensated by the bed mesh. 

In this text I will try to abbreviate all the details behind this procedure. For those interested in a more detailed coverage, but not for the SW-X4, please take a look at https://www.printsleo3d.com/screwtilt.


# General Description

Lets edit the `printers.cfg` file using the **fluidd** web interface.


## Fixing Distance Sensor Offset

One of the problems I found by measuring the distance between the nozzle tip and the sensor center mark is that the default values aren't correct.

Considering the changes on the distance sensor applied in [The Inductive Z‐Probe](The-Inductive-Z‐Probe) article, search the `[probe]` section and correct the offset of the probe depending on how it is mounted.

### Original Sensor Mount

```ini
[probe]
pin:PA8
x_offset:-13
y_offset: 16
...
```

### 180° Sensor Mount

```ini
[probe]
pin:PA8
x_offset:-13
y_offset: 10
...
```

## Adding a `[screws_tilt_adjust]` Section

Now navigate to the end of this section and before the next section (`[bed_mesh]` in my particular case), add a `[screws_tilt_adjust]` section, depending on your sensor mount position.

### `[screws_tilt_adjust]` Section for the Original Sensor Mount

```ini
[screws_tilt_adjust]
screw1: 60, 19
screw1_name: front left
screw2: 230, 19
screw2_name: front right
screw3: 230, 176
screw3_name: rear right
screw4: 60, 176
screw4_name: rear left
screw_thread: CW-M4
```

### `[screws_tilt_adjust]` Section for the 180° Sensor Mount

```ini
[screws_tilt_adjust]
screw1: 60, 25
screw1_name: front left
screw2: 230, 25
screw2_name: front right
screw3: 230, 195
screw3_name: rear right
screw4: 60, 195
screw4_name: rear left
screw_thread: CW-M4
```

### SW-X4 Plus: `[screws_tilt_adjust]` Section for the Original Sensor Mount

I don't own a X4 Plus and cannot confirm if the values are exact, but considering the 60mm larger bed size, the section should look like this:

```ini
[screws_tilt_adjust]
screw1: 60, 19
screw1_name: front left
screw2: 290, 19
screw2_name: front right
screw3: 290, 236
screw3_name: rear right
screw4: 60, 236
screw4_name: rear left
screw_thread: CW-M4
```

> Please consider checking this configuration the first on your printer. It is important that the distance sensor takes the measures exactly over the screw position.

### SW-X4 Plus: `[screws_tilt_adjust]` Section for the 180° Sensor Mount

I don't own a X4 Plus and cannot confirm if the values are exact, but considering the 60mm larger bed size, the section should look like this:

```ini
[screws_tilt_adjust]
screw1: 60, 25
screw1_name: front left
screw2: 290, 25
screw2_name: front right
screw3: 290, 255
screw3_name: rear right
screw4: 60, 255
screw4_name: rear left
screw_thread: CW-M4
```

> Please consider checking this configuration the first on your printer. It is important that the distance sensor takes the measures exactly over the screw position.



## Restarting Klipper

Save your changes and restart Klipper by clicking the **[Save & Restart]** button. Wait until Klipper is ready.


# Tilt Adjust

Now that the configuration is ready, you will notice a new button on your web interface called 
**[SCREWS_TILT_CALCULATE]**.

To perform a measurement, do the following steps:

![screws_tilt_calculate.jpg](images/screws_tilt_calculate.jpg)

- Press the **[ALL]** button to home all axis.
- Press the **[SCREWS_TILT_CALCULATE]** to read distance samples on the four screw positions of your bed.

At the end the command will list rotation amount for screws 2, 3 and 4, similar to this:

```
// 01:20 means 1 full turn and 20 minutes, CW=clockwise, CCW=counter-clockwise
// front left (base) : x=60.0, y=25.0, z=0.51350
// front right : x=230.0, y=25.0, z=0.47275 : adjust CW 00:03
// rear right : x=230.0, y=195.0, z=0.48050 : adjust CW 00:03
// rear left : x=60.0, y=195.0, z=0.45975 : adjust CW 00:05
```

Consider the following:
- `CW` means clockwise
- `CCW` means counter clockwise
- Use the top bed view to interpret `CW` and `CCW`
- Values are given in minutes.
- The first line exemplifies a use case.
- The front left screw  is the base and will never be changed
- Look at the bottom of your bed and start with a distance where all the mounting body and screws does not compress your aluminum+foam isolation material.
- Accept an error of 5 minutes as acceptable
- Repeat the procedure until you reduce these values to an acceptable error
- Before repeating the procedure, press the **[MOTORS OFF]** button so that the Z offset is resampled before a new tilt measurement.

After finish, please do an **Auto leveling** using the devices display. Then you are ready to use your printer normally.
