This article shows a configuration that improves the functionality of the main-board Fan.


# Introduction

The main-board fan was designed to cool the stepper drivers, which could get hot, specially when fast printing is used.

This pictures shows how it is mounted:

![main-board-stepper-cabling.jpg](images/main-board-stepper-cabling.jpg)

After this change, the following events will activate the main-board fan:
- Nozzle heater is turned on
- Heat Bed heater is turned on
- Any of the stepper drivers: X, Y or Z
- The fan speed is driven at max speed as long as any motion/heating element is on
- When all of these sources are turned off, the Main-board fan enters idle mode for 120 seconds.
- In idle mode the fan runs in 80% of its power.


# Applying Changes

Use the [fluidd web interface]((Fluidd-Access)) to edit your `printer.cfg` file.

- Locate the `[heater_fan section fan0]`; This is the one having `pin: PC7`. 
- Comment the entire section out, by adding a `#` at the beginning of each line.

Add the lines according to the example below:

```ini
#fan for main board
[controller_fan mainboard_fan]
pin: PC7
shutdown_speed: 1
fan_speed: 1.0
idle_timeout: 120
idle_speed: 0.8
heater: extruder,heater_bed
stepper: stepper_x,stepper_y,stepper_z
#[heater_fan mainboard_fan]
#pin: PC7
#shutdown_speed: 1
#heater_temp: 45.0
#fan_speed: 0.8
```

At the end, restart Klipper so that changes takes effect.
