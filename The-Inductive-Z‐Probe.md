**Version 2**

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


# Gathering Information

When researching the problem I collected the following information from various sources and from my own discoveries.


## **Tweak 1:** Offset of the Distance Sensor

Because nozzle and distance sensor cannot coexist on the same position, it is mounted nearby the nozzle. So Klipper needs to know what is the offset that separates one from another.

Before any kind of calibration, we have to investigate if the factory settings are correct.


## **Tweak 2:** Fine Tune the Klipper's Sample Algorithm

The most common way to improve the Z-Offset reading is by increasing the number of samples taken by the sensor. This is very easy and requires simple fine tuning of the `printer.cfg` file. 

Klipper averages the samples taken and use this result as Z-Offset. This uses the principle that averaging an infinite number of sample approximates to the real value because averaging removes the inherent noise of the system. Yes, in real world infinite is not practical, so we have to increase the total number of samples. Default firmware sets this to two samples. So 5 samples more than doubles that precision. Possibly for most users, a value of 10 is better since it will not increase the total print time too much.


## **Tweak 3:** Sensor Rotation

One Facebook user told me that one known procedure is to rotate the sensor horizontally 180°. Initial testings didn't show a sensible improvement.

The main issue here for the normal user is that the factory print head case collides with the sensor. which means you cannot close the print head. But if you have a customized print head cover, this will not be an issue.

Also, we have to fine tune the `printer.cfg` since the read spot of the sensor moves by 6 mm.


## **Tweak 4:** Slower Speed when Sampling Sensor

Another suggested option found on forums is to decrease the speed of the Z axis when the sensor is sampled. This is very obvious, since we will have less mechanical vibration during the procedure.


## **Tweak 5:** Filter Capacitors

One of the most classic rule for electronics design is the addition of filter capacitors to <big>**every**</big> active component.  
Actually two capacitors: One capable of storing energy to address current spikes of the circuit and a second that cuts high frequency which has the potential to reduce noise in the circuit.

By looking at the print head board I wasn't able to find them. Does the sensor incorporates them? I could not find this information on the data-sheet for the **Baolsen N3F-H4NB** or compatibles.

This issue bugs me a lot, because the printer has a long cable separating main board and print head and thats the typical condition where filtering makes more sense.


## **Tweak 6:** Attached Filament

It seems to me that when a filament is attached the quality of the reading gets worse. This is a understandable mechanical issue and there are no optimal way to fix this.


# Establishing a Test Procedure

Because we have too many variables there is an urge to have a systematic way to evaluate each mentioned characteristics. The first stimulation was to write some kind of script or code, that performs an automated way for that challenge, but, for my luck, I found an user that already did this for another printer.

Actually, a fantastic solution that I surely cannot compete. This can be found in [https://github.com/KiloQubit/probe_accuracy](https://github.com/KiloQubit/probe_accuracy).

> I had to change two parameters so that this script works for our case.


## Dividing the Problem in Steps

The `PROBE_ACCURACY` macro tests the accuracy of the probe and this will be used to verify the precision of the sensor. This works independently of the Z-Offset calibration.

So, regardless of the physical attributes of the sensor, tweaks 1) and 2) have to be done independently. 

Another point that we want to isolate is the use of an attached filament. This will be the final test, because it is never a good idea to add additional variables to a system being tested. In the case it has too much impact, it will obfuscate the other improvements.

After performing tweaks 1) and 2), we will use the automated test created by github user **KiloQubit**, and perform each tests incrementally in the following order:
- **Tweak 3:** Sensor rotation.
- **Tweak 4:** Speed reduction.
- **Tweak 5:** Filter capacitors on the print head.
- **Tweak 6:** Adding a filament.


# Z-Offset Calibration Tweaks

Like previously mentioned, we will do Tweaks 1) and 2) before runing statistical tests on the probe.

These are described next.


## **Tweak 1:** Setup the Sensor offset

By following the [Calibrating probe X and Y offsets](https://www.klipper3d.org/Probe_Calibrate.html#calibrating-probe-x-and-y-offsets) topic on Klipper documentation I determined slightly different values.

To apply this tweak, for the **factory default sensor mount**, do the following:

- Open the [web interface](Fluidd-Access)
- Click on the `printer.cfg` file to enter edit mode
- Press **[Ctrl]**+**[F]** to open the search box
- Type `[probe]` on the search box

![search-probe-section-fs8.png](images/search-probe-section-fs8.png)

Modify the `x_offset` and `y_offset` keys like the example below:
```ini
[probe]
pin:PA8
x_offset:-18
y_offset: 20
...
```


## **Tweak 2:** Increasing Number of Z-Offset Sample Steps

So, to optimize the Z-offset value we have to improve the quality of the probe and my proposal is to increase the total number of samples to 5 to reduce variance of the average value used as Z-Offset.

For this do the following steps:
- Open the [web interface](Fluidd-Access)
- Click on the `printer.cfg` file to enter edit mode
- Press **[Ctrl]**+**[F]** to open the search box
- Type `[probe]` on the search box

Perform the following changes:
- Change the `samples` to **5**
- If you are absolutely interested in a reliable Z-offset value, change this value to **10**.

> <big>**Very important here:** There are some configurations on this file that shall not be changed, unless you really know what you are doing. You can brick your printer!</big>

The result should look like this:

![edit-probe-section-fs8.png](images/edit-probe-section-fs8.png)

When ready, press the **Save & Restart** button so that the new values make effect.

> It is recommended to repeat bed mesh calibration after this modification.


# Running Tests and Statistics

For the following tests, the modifications proposed on the previous topic were done and Klipper restarted so that they takes place.

We run the test according to the instructions found in [https://github.com/KiloQubit/probe_accuracy](https://github.com/KiloQubit/probe_accuracy) to perform a lengthy test that runs for an hour, testing the Z-sensor accuracy.

The test consists of the normal motion initialization, where X, Y and Z are initialized.  
Then the test runs a script that calls `PROBE_ACCURACY` command repeatedly and captures the result, storing it into a file.

It has 4 phases:
- Runs 5 minutes with the cold system.
- Runs 35 Minutes with the heat bed at 70°C.
- Keeps heat bed and starts nozzle at 150°C for 15 minutes.
- Turns heaters off and waits to cool down for 15 minutes.

Recalling the *start print* script: It warms up the printer's bed and nozzle, then calibrates the Z-offset. The reader will notice in the upcoming results, that the distance sensor sensibility varies a lot with the temperature change. So, in the daily use of the device, temperatures are stable and regulated. Thus, read error and standard deviations makes sense mainly on phase 3 and also 2.

> All results of the tests performed in this article, were saved in https://github.com/grumat/artillery-x4-pro_config/tree/main/z-offset-test/data.


## Factory Default Configuration

The graphic below displays the result obtained with the standard configuration:

![probe_accuracy_0.jpg](images/probe_accuracy_0.jpg)

### Results

Start Condition:
- Bed Temperature: 27.7
- Nozzle Temperature: 28.2

Stats for Moving Window of 10 Consecutive Elements:
- Total Diff/StdDev: 29.09 µm / 8.71 µm
- Phase 1 Diff/StdDev: 30.62 µm / 9.19 µm
- Phase 2 Diff/StdDev: **29.64 µm** / **8.88 µm**
- Phase 3 Diff/StdDev: **28.21 µm** / **8.42 µm**
- Phase 4 Diff/StdDev: 27.58 µm / 8.30 µm

Offset Shift for Power Supply Load:
- Bed Power On: -9.62 µm
- Nozzle Power On: 6.12 µm

### Some Considerations

The graph has lots of information: 
- The scale left refers to the temperature, which applies to the blue and red lines
- The blue line refers to the heat bed and the blueish background is the phase when it is turned on.
- The red line refers to the nozzle temperature and the reddish background is the phase when the activation of the nozzle is added to the heat bed.
- The black vertical lines are the difference. This is the difference of the lowest and the highest sampled value. More detail on this later. The right scale refers to these values.
- The grey dots refers to the standard deviation of the samples. The more accurate a sensor is the lower is this value. Note that the rightmost scale refers to this data.

We are mostly interested in the standard deviation, specifically the value for phase 3, which is what happens in a real world use case. The value of **Z stddev** is **8.42µm** and it is the average of a moving window of StdDev of 10 samples. In words: Compute the StdDev of 10 consecutive samples, advance one sample and repeat until no more data available. Each result is stored in a collection from which we obtain the average.  
This grouping makes sense, since the Z-offset is calculated only once on a *instant set of samples* and temperature just shifts to them.

The black vertical bars are min and max of the obtained Z-offset and the following important observations should be considered:
- The **Z (mm)** scale refers to them
- Our target is to reduce the amplitude ("Z-range") of these vertical bars. To match the real world use case again, the phase 3 values are the one we have to watch for. For instance, the variation is **28.21 µm**, which is more than what Klipper documentation suggests.
- Note that for this test, a Z-offset calibration is done with **cold heat-bed**. The Z-probe shifts it's reading when the temperature rises, by almost 0.04 mm. This is quite a lot! But, it is not the really relevant, because the print start script calibrates Z-offset only when the heat bed is at working temperature. 
- Also there seems to be a correlation with the current drawn of the power supply. Note that when the blue area starts the heat bed is using 100% of its power capacity to warm up and a sudden variation on the Z-offset is also observed. Coincidence? This could be explained by the missing capacitors or some inductive signal affecting the probe.
- Some temperature compensation seems to exist on the sensor, because graph starts to shift in direction of its initial value, reducing the difference by almost 0.02mm, while temperature is constant. 
- The offset variation also happens when the nozzle heats. This could be related to the fan nearby, blowing the cold end. The filter capacitor theory may also be the case here. 


## **Tweak 3:** Rotating Sensor

> For this tweak you should have a custom print head cover. The factory default cover collides with the sensor. That is probably the reason why the factory mounts it on the wrong orientation. Costs for a new plastic mold is high even in China.

This pictures show the printhead with the extruder removed:

![proximity-sensor.jpg](images/proximity-sensor.jpg)

Just remove the screw that fixes the proximity sensor, rotate it 180° horizontally and fix it again. Make sure that the sensor is orthogonal to the print head when fixing the screw.

After the modification, the result looks like this:

![proximity-sensor-swapped.jpg](images/proximity-sensor-swapped.jpg)

The sensor is at the bottom right of the printhead body.

Another important settings you have to adjust after this rotation is the new probe offset position. Edit the `printer.cfg` file and search the `[probe]` section.  
Because the sensor spot moved 6 mm in direction of the nozzle tip, change the `y_offset` parameter from **17** to **14**.

```ini
[probe]
pin:PA8
x_offset:-18
y_offset: 14
#z_offset: 0.160
speed: 10.0
samples: 5
samples_result: average
sample_retract_dist: 5.0
samples_tolerance_retries: 5
```

After all these changes, save the file and restart Klipper. 

> **Important to mention:** after this change you have to recalibrate your printer: **Z-offset** and **bed mesh**.

The following graphic shows as a result of the accuracy test:

![probe_accuracy_180.jpg](images/probe_accuracy_180.jpg)

### Results

Start Condition:
- Bed Temperature: 28.4
- Nozzle Temperature: 28.7

Stats for Moving Window of 10 Consecutive Elements:
- Total Diff/StdDev: 14.86 µm / 4.56 µm
- Phase 1 Diff/StdDev: 13.23 µm / 4.06 µm
- Phase 2 Diff/StdDev: **15.31 µm** / **4.67 µm**
- Phase 3 Diff/StdDev: **13.96 µm** / **4.33 µm**
- Phase 4 Diff/StdDev: 15.39 µm / 4.71 µm

Offset Shift for Power Supply Load:
- Bed Power On: -5.00 µm
- Nozzle Power On: 8.63 µm

### Some Comments

It is incredible how a simple change like this, reduced the error to the half.

Because this modification shows that is a quality gain we will keep it and go to the next tweak.


## **Tweak 4:** Slowing Down Calibration Speed

The next optimization that we want to perform, is to reduce the mechanical vibrations, by reducing the speed.

Edit the `printers.cfg` file and search the `[probe]` section. We will reduce the speed from **10.0** to **5.0** mm/s. 

Because no calibration is performed when lifting the Z axis, we add the `lift_speed: 10.0` line so that it rises on a faster speed.

We saw improvements on the previous tweaks. Now we can force Klipper to only accept min/max ranges that are more accurate. For this, we reduce the value of `samples_tolerance`.

The configuration section should look like this:

```ini
[probe]
pin:PA8
x_offset:-18
y_offset: 14
#z_offset: 0.160
speed: 5.0
lift_speed: 10.0
samples: 5
samples_result: average
sample_retract_dist: 5.0
samples_tolerance: 0.025
samples_tolerance_retries: 5
```

Save the file and restart Klipper to reload changes. 

> **Important to mention:** after this change you have to recalibrate your printer: **Z-offset** and **bed mesh**.

The new results can be seen on the graph below:

![probe_accuracy_slow.jpg](images/probe_accuracy_slow.jpg)

### Results

Start Condition:
- Bed Temperature: 35.2
- Nozzle Temperature: 34.0

Stats for Moving Window of 10 Consecutive Elements:
- Total Diff/StdDev: 12.59 µm / 3.85 µm
- Phase 1 Diff/StdDev: 9.77 µm / 3.03 µm
- Phase 2 Diff/StdDev: **13.12 µm** / **4.03 µm**
- Phase 3 Diff/StdDev: **12.29 µm** / **3.73 µm**
- Phase 4 Diff/StdDev: 12.36 µm / 3.71 µm

Offset Shift for Power Supply Load:
- Bed Power On: -10.75 µm
- Nozzle Power On: 9.25 µm

### Comments

Again, the standard deviation and min/max ranges reduced in all phases.

> **Shame on me!** One problem of this test that I don't let the printer cool down sufficiently and the test started with a considerable bed temperature. This affects the *offsets variation*, that is more present on previous essays.  
Sorry, I cannot repeat this test because when I noticed it the tweak 5 was already applied and it cannot be easily undone.

Because this modification shows that is a quality gain we will keep it and go to the next tweak.


## **Tweak 5:** Adding a Filter Capacitor

Since I observed on the previous graphs that the switching of a high current element causes immediate shift of the sample values, which is unrelated to temperature, I am very confident that the proximity sensor does not incorporate significant filtering on its power pins.

If this is true, this is a serious design flaw of this printer, that costs just a couple of cents to be fixed.

For this tweak, we need to combine two capacitors. One acting as a energy storage and the other for high frequency cut. Because of physical restrictions you cannot have both properties on a capacitor of this size and this explains why two capacitors are needed.

This combination helps producing a smooth supply voltage to any active component. This is so common, that every circuit has lots of them spread out on the circuit board. These have to be as near as possible to the power input of the active component. This recommendation is valid specially if you have almost 1m long flat cable separating your power supply from your active device.

The flat cable acts like a big *antenna* capturing specially high frequency noise. Also, it has resistance and sufficient length that we can talk about *impedance*. This is a very complex matter, haunting engineers for decades, on many branches of electronic devices.  
The proposed solution is cheap, simple and produces good results, although still not perfect. 


### Removing the Auxiliary Board

For this optimization you will have to take the extruder apart:
- Make sure the printer is turned off
- Disconnect the flat cable.
- Remove the two screws and the top cover.
- Remove the 3 screws of the Stepper E.
- Now that all parts are loose, gently disconnect the connectors. Note that this tiny connector and cables are really delicate. Do not pull the cables. Connectors can be removed with patience; it also helps using a tweezer or the tip of a screw-driver.
- After all components are disconnected and safely stored, remove the two screws that holds the *auxiliary board*.

This board looks like this picture:

![ph-board-front.jpg](images/ph-board-front.jpg)

As a reference, these are the connections:
- Stepper motor, with pins marked **1B**, **1A**, **2A** and **2B**.
- Proximity sensor, with pins marked **24V**, **NC**, **Z+S** and **Z+G**.
- The heater uses a bigger connector so that a 48W heater can work reliably. The pins are marked with **HE0+** and **HE0-**.
- The connector for the cold end fan is marked with **FAN0+** and **FAN0-**. 
- The connector for the LEDs have pins **5V**, **GND** and **L-S**.
- The thermistor is connected to the connector having pins **TE+** and **TE-**.
- The fan used for part cooling, attached to the print head plastic cover is connected on the other side and the connector is marked with **FAN1-** and **FAN1+**.


### Building the Filter

Because we don't have too much space, we have to use SMD technology. I have a 100µF/25V bipolar SMD laying around here, that will be used as current buffer. Actually I would recommend a 35V or 50V part, but I don't have one of that size. The other capacitor is a conventional *thru-hole* having 43nF that will work as high frequency filter.

As a rule of thumb there are no *exact* value for these components:
- For energy buffer you have to use something having 10µF or more and a voltage above 25V. For SMD technology 35V or more is recommended because they suffer degradation on their limits. You can use a unipolar capacitor as well, but note that the `+` pin should be attached to the 24V pin.
- For the high frequency filter use something in the range of 100nF. Pass through components are usually better, but SMD options of high quality specification can also do the job.

Both capacitors have to be connected in parallel. This picture shows the final result:

![sensor-filter-caps.jpg](images/sensor-filter-caps.jpg)

Then I encapsulated them with a shrink tube.

### Adding the Filter to the Board

Find the sensor connector on your board. Below you have a clear picture showing my setup.

The filter shall be added between **24V** and **Z+G**. If you use a polarized capacitor make sure that the positive mark (`+`) is soldered to the **24V** pin. 

> Note that **Z+G** is actually the same as **GND**, but don't you dare joining both together. This wire goes separately until the main board which joins the connection there. This is an important design that avoids a phenomenon called *ground loop*, a well known noise source.

The final result is shown below:

![ph-board-with-filter.jpg](images/ph-board-with-filter.jpg)

> I advice to use a multimeter to control short circuits before reassembling your print head.


### Performing the Test

Now look at the new figures:

![probe_accuracy_slow_cap.jpg](images/probe_accuracy_slow_cap.jpg)


### Results

Start Condition:
- Bed Temperature: 29.0
- Nozzle Temperature: 29.0

Stats for Moving Window of 10 Consecutive Elements:
- Total Diff/StdDev: 12.10 µm / 3.73 µm
- Phase 1 Diff/StdDev: 10.99 µm / 3.39 µm
- Phase 2 Diff/StdDev: **12.63 µm** / **3.89 µm**
- Phase 3 Diff/StdDev: **11.32 µm** / **3.48 µm**
- Phase 4 Diff/StdDev: 11.91 µm / 3.72 µm

Offset Shift for Power Supply Load:
- Bed Power On: -10.88 µm
- Nozzle Power On: 8.75 µm


### Comments

In general, we can observe an improvement, although marginal. The improvement was up to 7%.

I recommend the addition of these capacitors. But if you don't have the skills or material to perform it you are good to go with the previous enhancements.


## **Tweak 6:** Loading Filament

Now that we have an optimized figure I added a filament and repeated the test once more:

![probe_accuracy_slow_cap.jpg](images/probe_accuracy_filament.jpg)


### Results

Start Condition:
- Bed Temperature: 30.3
- Nozzle Temperature: 31.2

Stats for Moving Window of 10 Consecutive Elements:
- Total Diff/StdDev: 14.73 µm / 4.49 µm
- Phase 1 Diff/StdDev: 41.04 µm / 12.64 µm
- Phase 2 Diff/StdDev: **12.99 µm** / **3.96 µm**
- Phase 3 Diff/StdDev: **12.14 µm** / **3.67 µm**
- Phase 4 Diff/StdDev: 11.66 µm / 3.53 µm

Offset Shift for Power Supply Load:
- Bed Power On: 5.00 µm
- Nozzle Power On: 10.00 µm


### Comments

I really cannot figure out what happened on the Phase 1. Results are catastrophic! And when the heaters starts all of a sudden proximity sensor starts to behave normally. My unconfirmed theory is that a plastic blob was on the nozzle. As soon as the heat bed has reached the glass transition temperature standard deviation stabilizes.

Observing the phase 2 and 3 we can clearly see that the filament did not caused any worrying variance on the results, probably within the systems inherent error range.


# Results Table

|                             | Original |  180°  | + Slow | + Filter | + Filament |
|-----------------------------|:--------:|--------|--------|----------|------------|
| Bed Start Temp (°C)         |   27.7   |  28.4  |  35.2  |   29.0   |    30.3    |
| Nozzle Start Temp (°C)      |   28.2   |  28.7  |  34.0  |   29.0   |    31.2    |
| Phase 1 Diff (µm)           |   30.62  |  13.23 |   9.77 |   10.99  |    41.04   |
| Phase 2 Diff (µm)           |   29.64  |  15.31 |  13.12 |   12.63  |    12.99   |
| Phase 3 Diff (µm)           |   28.21  |  13.96 |  12.29 |   11.32  |    12.14   |
| Phase 4 Diff (µm)           |   27.58  |  15.39 |  12.36 |   11.91  |    11.66   |
| Total Diff (µm)             |   29.09  |  14.86 |  12.59 |   12.10  |    14.73   |
| Phase 1 StdDev (µm)         |    9.19  |   4.06 |   3.03 |    3.39  |    12.64   |
| Phase 2 StdDev (µm)         |    8.88  |   4.67 |   4.03 |    3.89  |     3.96   |
| Phase 3 StdDev (µm)         |    8.42  |   4.33 |   3.73 |    3.48  |     3.67   |
| Phase 4 StdDev (µm)         |    8.30  |   4.71 |   3.71 |    3.72  |     3.53   |
| Total StdDev (µm)           |    8.71  |   4.56 |   3.85 |    3.73  |     4.49   |
| Bed Power On Offset (µm)    |   -9.62  |  -5.00 | -10.75 |  -10.88  |     5.00   |
| Nozzle Power On Offset (µm) |    6.12  |   8.63 |   9.25 |    8.75  |    10.00   |


# Final Considerations

Following information is relevant:
- The complete set of improvements reduces the inherent system up to 60%.
- Applying just two of the proposed tweaks, produces a decent improvement (up to 55% reduction).
- Users with electronic knowledge can obtain up to 7% results improvement.
- Printers that use the same sensor, like Elegoo Neptune 4 can also profit from the information covered here.


## Alternatives to Proximity Sensor

As weird as it may seem, inductive proximity sensors reads the so-called *eddy currents*. These currents produce very subtle variations on the magnetic field when conductive materials are nearby. This includes non magnetic metals. Then manufacturer builds in a high gain amplifier into the internal probe case. As a consequence, almost everything can influence the results, even a nearby tip of a screwdriver. 

Various literature point out that these sensors are quite sensible to magnetic fields, high current variations and high voltage variations and even nearby wires should be avoided. Even the assembly of two of these sensors, side by side, have limitations. 

> One of the main advantages of the proximity sensor is that it is really durable. They are designed for industrial applications resistant to most chemicals, oil and dust.

I am still thinking of a way to use a BL-Touch of good quality, but they seem too big to fit inside this printhead. Also, there is no free wire on the flat cable for the servo signal. This means, adding a servo signal is not directly possible without deactivating another feature.

Another try, could be the use of Panasonic GX-H12A proximity sensor, which looks compatible, but a more well known brand. Parameters are almost identical, probably a chinese clone. Even pictures on the data-sheet are clones. But there is a chance that the Japanese device is better.  
Price is really a concern.

I tried to bundle my sensor with Alu-tape, which caused permanent **on** switch. I had to remove 3 to 4mm Alu-tape from the tip so it could operate again.


## Information on Proximity Sensors

I found some helpful information in ti.com and pepperl-fuchs.com. Texas Instruments encourages you to experiment different mounting solutions.

My theory why rotating the sensor works, is because if has an improved shielding of the print head back metal part, like a *sun hat*. Also, the manufacturer expects clearly that the metal plate is attached to specific side. Some internal optimizations may exist in regard of this assumption.  
See one picture I found:

![proximity-sensor-specs.jpg](images/proximity-sensor-specs.jpg)

The top left diagram shows a clear mounting orientation.

-----

# **APPENDIX 1:** Option for the Perfectionist

If you really takes precision seriously, I propose below an improved setting in the `printer.cfg` file, that has worked nice for me.

```ini
[probe]
pin:PA8
x_offset:-18
# This is for the 180° rotate sensor
y_offset: 14
speed: 3.0
lift_speed: 12.0
samples: 10
samples_result: average
sample_retract_dist: 5.0
samples_tolerance: 0.025
samples_tolerance_retries: 5
```

In summary:
- Fixed sensor offsets
- Very slow speed (3 mm/s)
- Increased lift speed (optional)
- Average of up to 10 samples.


# **APPENDIX 2:** Additional Resources

Interestingly these sensors can be found in a lot of brands. Noticeably data sheet images are very similar, even not identical, regardless of the brand.  
Some examples: BAOLSEN, TOTHEE, CLOWEIT, OMCH, AUCHTEL

Information gathered about this sensor.

| Property                | Information                                             |
|-------------------------|---------------------------------------------------------|
| Manufacturer            | BAOLSEN
| Website                 | http://www.baolesen.com (no https access!)
| Product page            | http://www.baolesen.com/vs-html/chanpinxinxi/jiejinkaiguan/2017/0901/75.html
| Datasheet               | [1-1ZP6141Q0.pdf](http://www.baolesen.com/uploads/soft/190806/1-1ZP6141Q0.pdf)
| Output Type             | NPN NO
| Operation Distance      | 4.0 mm &plusmn;8%
| Stable Sensing Distance | 0 to 3.3mm
| Repeatability           | Perpendicular to sensing axis: 0.04mm or less
| Supply Voltage          | 12 to 24V DC (10% Ripple)
| Current Consumption     | 15mA or less
| Maximum sink current    | 100mA
| Response frequency      | 500Hz
| Protection              | IP67 (Panasonic IP68)
| Ambient Temperature     | -25 to +70°C
| Sensing variation (T)   | &plusmn;8% in the -25 to 70°C range
| Sensing variation (V)   | &plusmn;2% in to 10% supply voltage fluctuation
| Equivalence             | Panasonic GX-H12A ([Data-sheet](https://github.com/grumat/artillery-x4-pro_config/blob/main/z-offset-test/sensor/mn_gxfh_user_pidsx_en.pdf); [Data-sheet 2](https://octopart.com/fed3d584-e74e-49d7-a77d-ecb1fe3ee42d))
| Equivalence 2           | Generic BX6-H4

Interestingly **all** specifications are almost identical between Baolsen and Panasonic data-sheets. It is a drop in replacement, with the exception of the *Protection*.

By reading the data-sheet, I see no real care for distance precision on that type of devices. It is more an industrial application to help motion control.

## Dimensions

![baolsen-dimensional.jpg](images/baolsen-dimensional.jpg)


## Influence of Surrounding Metal

![sensor-distances.jpg](images/sensor-distances.jpg)


# My Observations to the Manufacturer Specs

Lets look at the most important parameters.


## Output Type

This is the diagram:

![output-type-fs8.png](images/output-type-fs8.png)

The output type of this device is open collector. I suppose that the load is a pull-up resistor to the MCU 3.3V level. But you have almost **1m cable** separating the sensor from the MCU input pin.  
In such an application it is not recommended the use of a weak pull-up resistor. This is because all the cabling are exposed to a noisy environment. Ideally, we should select a resistor that matches the cable impedance. Without this concern, an inherent propagation jitter could happen, which depends on the noise.

> I will keep an eye on this matter and provide updates when more information is available.


### Repeatability

This assumes a series of readings. Considering that temperature is stable, we aren't subject to the 8% Temperature Sensing Variation, which is abysmal.

The **0.04mm** value is quite above the value indicated by Klipper, which is 0.025mm. The factory configuration uses two samples, which should mathematically fall in this target range. But I frequently notice my printer repeating samples again, because the **0.03** in `samples_tolerance` rejects the sample. This proves that the **0.04mm** is quite common.

The reality is that **0.04mm** is only in ideal conditions. In the print head unit, the extruder fan is close to the sensor. Other high current sources are also common and switching on and off by the PID regulator. So we can assume that we will have more than 0.04mm variation in this input. So the recommendation on Tweak 2 is quite realistic.  
Actually, sampling 10 times will additionally halve this error, while not causing a considerable print time increase.


### Ambient Temperature and Temperature Sensing Variation

I found this graph on a Panasonic brochure:

![ambient-temperature.jpg](images/ambient-temperature.jpg)

The 8% error applies to the -25 to +70°C. And this is on the PETG range and even more, for other materials we can go up to +100°C. And notice that this is a source of variation that increases exponentially.

The recommendations on *Repeatability section* applies here as well.


### Supply Voltage Sensing Variation

What caused me some worries, was that statistical tests revealed at least 3% improvement when reducing the ripple on the supply voltage of the proximity sensor. The data-sheet reveals 2% variation for a 10% voltage range. 

Two possibilities here:
- Baolsen sensor does not follow *cloned* specs
- Supply voltage varies too much because of the cabling
- Ripple and noise may be too high

I am inclined to believe in the last option.

