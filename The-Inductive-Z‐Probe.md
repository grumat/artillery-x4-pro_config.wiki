# Summary

This is the _Achilles tendon_ of this printer. According to the specification, an inductive proximity sensor has repeatability error of 0.04 mm, while a BL-Touch sensor achieves a 10 factor improvement.

Klipper documentation says the following: _If the results of the test show a range value that is greater than 25 microns (.025mm) then the probe does not have sufficient accuracy for typical bed leveling procedures._

So, every printer that uses a inductive proximity sensor will not produce consistent Z-offsets.

## Verifying Probe Accuracy

Open the [web interface](Fluidd-Access) of your printer and type in the console the following command:

```sh
PROBE_ACCURACY
```

The command will test the probe 10 times and display the results, similar like this:

```
20:48:59 $ PROBE_ACCURACY
20:48:59 // PROBE_ACCURACY at X:120.000 Y:120.000 Z:5.000 (samples=10 retract=5.000 speed=8.0 lift_speed=8.0)
20:49:00 // probe at 120.000,120.000 is z=0.095000
20:49:02 // probe at 120.000,120.000 is z=0.102500
20:49:04 // probe at 120.000,120.000 is z=0.110000
20:49:05 // probe at 120.000,120.000 is z=0.097500
20:49:07 // probe at 120.000,120.000 is z=0.100000
20:49:08 // probe at 120.000,120.000 is z=0.095000
20:49:10 // probe at 120.000,120.000 is z=0.102500
20:49:12 // probe at 120.000,120.000 is z=0.105000
20:49:13 // probe at 120.000,120.000 is z=0.105000
20:49:15 // probe at 120.000,120.000 is z=0.097500
20:49:15 // probe accuracy results: maximum 0.110000, minimum 0.095000, range 0.015000, average 0.101000, median 0.101250, standard deviation 0.004637
```

The last line displays the statistics. The range value specifies the quality of the test. Klipper documentation states that this value should be less than **25 microns** (0.025mm), which in my case is still on a valid range.

Checking the results, you can see that the standard deviation for these 10 samples is still very stable. 

This actually means that if you make a lot of samples the probe converges to a stable value, but it may happen that some sample deviates to much, explaining the big range value we observe.

On the standard installation of the printer, Klipper will try just two samples for the calibration and if the range is more than **0.03mm** additional samples will be done. 

> **Note 1:** Higher temperatures will reduce the precision of the probe and more variation is expected.

> **Note 2:** If you repeat the test you will notice that the values varies a lot, demonstrating that this type of sensor is not very stable.


# Improving Z-Offset

So, to optimize the Z-offset value we have to improve the quality of the probe and my proposal is to increase the total number of samples to 5 to reduce variance of the average value used as Z-Offset.

For this do the following steps:
- Open the [web interface](Fluidd-Access)
- Click on the `printer.cfg` file to enter edit mode
- Press **[Ctrl]**+**[F]** to open the search box
- Type `[probe]` on the search box

![search-probe-section-fs8.png](images/search-probe-section-fs8.png)

Perform the following changes:
- Change the `samples` to **5**

> Although there are room for other improvements, do not change other values before reading the Klipper documentation for more details. You could brick your printer.

The result should look like this:

![edit-probe-section-fs8.png](images/edit-probe-section-fs8.png)

When ready, press the **Save & Restart** button so that the new values make effect.

> It is recommended to repeat bed mesh calibration after this modification.

# Some Results

The table below illustrates some results that were acquired all in a row. Here we check stability.


|   Max    |   Min    |  Range   |   Avg    |  Median  |  StdDev  |
|----------|----------|----------|----------|----------|----------|
| 0.097500 | 0.087500 | 0.010000 | 0.092000 | 0.090000 | 0.003317 |
| 0.095000 | 0.085000 | 0.010000 | 0.090000 | 0.090000 | 0.002958 |
| 0.095000 | 0.082500 | 0.012500 | 0.089250 | 0.088750 | 0.004191 |
| 0.100000 | 0.085000 | 0.015000 | 0.089250 | 0.087500 | 0.004039 |
| 0.100000 | 0.082500 | 0.017500 | 0.091000 | 0.091250 | 0.005025 |
| 0.090000 | 0.082500 | 0.007500 | 0.087000 | 0.087500 | 0.002915 |
| 0.090000 | 0.082500 | 0.007500 | 0.087500 | 0.087500 | 0.002236 |
| 0.095000 | 0.085000 | 0.010000 | 0.089750 | 0.090000 | 0.002839 |


Values before the modification:

|   Max    |   Min    |  Range   |   Avg    |  Median  |  StdDev  |
|----------|----------|----------|----------|----------|----------|
| 0.127500 | 0.070000 | 0.057500 | 0.095250 | 0.092500 | 0.015590 |
| 0.132500 | 0.075000 | 0.057500 | 0.092500 | 0.088750 | 0.015732 |
| 0.107500 | 0.077500 | 0.030000 | 0.094250 | 0.095000 | 0.009940 |
| 0.107500 | 0.072500 | 0.035000 | 0.095250 | 0.097500 | 0.010455 |
| 0.105000 | 0.070000 | 0.035000 | 0.084750 | 0.083750 | 0.010808 |
| 0.110000 | 0.082500 | 0.027500 | 0.092250 | 0.091250 | 0.008020 |
| 0.117500 | 0.062500 | 0.055000 | 0.096250 | 0.098750 | 0.016479 |
| 0.120000 | 0.075000 | 0.045000 | 0.093250 | 0.092500 | 0.013465 |

