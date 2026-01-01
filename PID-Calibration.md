This article shows how to perform PID calibration.


# Introduction

Temperature regulation for the nozzle and the print bed uses a well known algorithm called *PID regulator* (i.e. Proportional-Integral-Derivative controller). A default factory value is delivered with your printer for a generic case.

To improve your printer, considering your specific setup, just run the PID calibration on your local device.

> Please reserve some time to do this, because the calibration of your heat bed is quite lengthy.


# Performing PID Calibration of the Extruder

Please make sure your printer has filament loaded into it.

Open your [fluidd access]((Fluidd-Access)) and open the Console. 

To calibrate your extruder, type:
```
PID_CALIBRATE HEATER=extruder TARGET=220
```

This should look like this:

![pid-calibration.jpg](images/pid-calibration.jpg)

Then press **[Send]** to execute the command.

Wait until the following message happens:
```
// PID parameters: pid_Kp=xx.xxx pid_Ki=xx.xxx pid_Kd=xx.xxx
// The SAVE_CONFIG command will update the printer config file
// with these parameters and restart the printer.
```

Now type:

```
SAVE_CONFIG
```

This will save the calibration values.


# Performing PID Calibration of the Heat Bed


Similarly, to calibrate your extruder, type:

```
PID_CALIBRATE HEATER=heater_bed TARGET=60
```

This process is much slower than the first. Wait until the following message happens:
```
// PID parameters: pid_Kp=xx.xxx pid_Ki=xx.xxx pid_Kd=xx.xxx
// The SAVE_CONFIG command will update the printer config file
// with these parameters and restart the printer.
```

Now type:

```
SAVE_CONFIG
```

This ends the calibration.


# Additional Information

- [Klipper documentation &ndash; Calibrate PID settings](https://www.klipper3d.org/Config_checks.html?h=pid#calibrate-pid-settings)
- [Klipper PID Tuning &ndash; How to Guide](https://www.obico.io/blog/klipper-pid-tuning/)

