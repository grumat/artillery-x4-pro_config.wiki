This article shows a configuration that improves the functionality of the main-board Fan.

## Changes History:

| Date       | Changes Description |
|------------|---------------------|
| 2025-06-19 | Main-board fan pin was fixed. |


# Introduction

The main-board fan was designed to cool the stepper drivers, which could get hot, specially when fast printing is used.

This pictures shows how it is mounted:

![main-board-stepper-cabling.jpg](images/main-board-stepper-cabling.jpg)

After this change, the following events will activate the main-board fan:
- Nozzle heater is turned on
- Heat Bed heater is turned on
- Any of the stepper drivers: X, Y, Z or E
- The fan speed is driven at 80% speed as long as any motion/heating element is on
- When all of these sources are turned off, the Main-board fan enters idle mode for 180 seconds.
- In idle mode the fan runs in 70% of its power.


# Applying Changes

Use the [fluidd web interface]((Fluidd-Access)) to edit your `printer.cfg` file.

- Locate the `[heater_fan fan2]` section; this is the one having `pin: PC9`. 
- Comment the entire section out, by adding a `#` at the beginning of each line.

Add the lines according to the example below:

```ini
#fan for main board
[controller_fan mainboard_fan]
pin: PC9
shutdown_speed: 1
fan_speed: 0.8
idle_timeout: 180
idle_speed: 0.7
heater: extruder,heater_bed
#stepper: stepper_x,stepper_y,stepper_z
```

At the end, restart Klipper so that changes takes effect.

> *If you use very high acceleration values for your prints, consider increasing the ratio of `fan_speed`.*

