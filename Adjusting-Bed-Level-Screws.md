This article describes a semi-automated way to calibrate the screws for the Artillery Sidewinder X4 Pro (not S1).

## Changes History:

| Date       | Changes Description |
|------------|---------------------|
| 2025-06-27 | Fixed settings for the X4-Plus. |

# Background Information

The SW-X4 Pro and Plus have the possibility to adjust the bed tilt through the 4 screws that levels the bed.  
In recent series, this feature is not present, and all levelling is compensated by the bed mesh. 

In this text I will try to abbreviate all the details behind this procedure. For those interested in a more detailed coverage, but not for the SW-X4, please take a look at https://www.printsleo3d.com/screwtilt.


# Before we Begin

Before starting, look at the bottom of your bed and and make sure that no slinger body part, including its screws, does not compress your aluminum+foam isolation material. A gentle touch of a screw head and the aluminum foil is ok.

If needed you should pre-level the bed, so that screws are half-ways: not too loose and not too tight.

You can use the printer panel to perform the first approximation. You don't have to be so exact here.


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


### SW-X4 Pro: `[screws_tilt_adjust]` Section for the Original Sensor Mount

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


### SW-X4 Pro: `[screws_tilt_adjust]` Section for the 180° Sensor Mount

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
screw1: 170, 147
screw1_name: center
screw2: 42, 17
screw2_name: front left
screw3: 292, 17
screw3_name: front right
screw4: 292, 147
screw4_name: center right
screw5: 292, 277
screw5_name: rear right
screw6: 42, 277
screw6_name: rear left
screw7: 42, 147
screw7_name: center left
screw_thread: CW-M4
```

> Please double check this configuration on your SW-X4 Plus printer: The target is that the distance sensor takes measures exactly over each screw position.


### SW-X4 Plus: `[screws_tilt_adjust]` Section for the 180° Sensor Mount

I don't own a X4 Plus and cannot confirm if the values are exact, but considering the 60mm larger bed size, the section should look like this:

```ini
[screws_tilt_adjust]
screw1: 170, 155
screw1_name: center
screw2: 42, 25
screw2_name: front left
screw3: 292, 25
screw3_name: front right
screw4: 292, 155
screw4_name: center right
screw5: 292, 285
screw5_name: rear right
screw6: 42, 285
screw6_name: rear left
screw7: 42, 155
screw7_name: center left
screw_thread: CW-M4
```

> Please double check this configuration on your SW-X4 Plus printer: The target is that the distance sensor takes measures exactly over each screw position.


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
// front right : x=230.0, y=25.0, z=0.47275 : adjust CW 00:23
// rear right : x=230.0, y=195.0, z=0.48050 : adjust CW 00:03
// rear left : x=60.0, y=195.0, z=0.45975 : adjust CW 00:05
```

Consider the following:
- The first line indicates how to interpret a value.
- Values are given in minutes.
- `CW` means clockwise
- `CCW` means counter clockwise
- Use the top bed view to interpret `CW` and `CCW` rotation.
- The front left screw is the base and will never be changed.
- An error of 5 minutes is acceptable
- Repeat the procedure until you reduce each screw to this acceptable range.
- Before repeating the procedure, press the **[MOTORS OFF]** button so that the Z offset is resampled before a new tilt measurement.

After finish, please do an **Auto leveling** using the devices display. Then you are ready to use your printer normally.
