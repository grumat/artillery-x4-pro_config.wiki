This article shows a configuration that improves the functionality of the main-board Fan.


# Introduction

The main-board fan was designed to cool the stepper drivers, which could get hot, specially when fast printing is used.

This pictures shows how it is mounted:

![main-board-stepper-cabling.jpg](images/main-board-stepper-cabling.jpg)

After this change, the following 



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
