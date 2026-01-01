Klipper offers a web interface that offers more advanced management tools.

To access your **fluidd** web interface, make sure you are connected to your WIFI network.

On your printer, select the **[Set]** button and the **[Net]** tab. This will display a picture similar to the following:

![ip-address-fs8.png](images/ip-address-fs8.png)

Take note of your IP address, which varies from case to case. In my case it is `192.168.0.171`.

Open your favorite browser and type in your IP address to access the **fluidd** web interface:

<img src="images/type-ip-address-fs8.png" style="width:100%; height:auto;">

This access your Klipper installation of your printer and displays the **fluidd** web interface, which looks like this:

<img src="images/fluidd-fs8.png" style="width:100%; height:auto;">

*Sometimes the first time to access this page will show it in Chinese. Click on the cog to adjust language settings.*

This is the main page which allows to monitor and control your printer.

Alternatively, you can add the web page in Orca Slicer and obtain a perfect integration:

![orca-web-interface-fs8.png](images/orca-web-interface-fs8.png)

Use the **Device** tab to access the printers web page.


# Some Use cases

Next I will some available operations.

## Temperature Control

This is a summary of how to operate nozzle or bed temperatures:

![Temperature Control](images/temp-control-fs8.png)

## Print Job control

This box allows one to control the print job, like interrupt or re-print a file:

![job-control-fs8.png](images/job-control-fs8.png)


## Motion Control

The following toolbox control motion system of your printer:

![Motion Control](images/motor-control-fs8.png)

To use it, you should press the **[All]** button so that all axis are initialized.


### Axis Movement

You can click on the arrows buttons to move to the desired direction. Note that you have a scale varying from **0.1** up to **100** to specify the step amount to move.


#### Move an axis to an absolute position

You can enter a value on one of the **X**, **Y** or **Z** box to move to an absolute position you typed.


### Extruder

You can control retraction and extrusion through the existing buttons or typing a value on the box.

Very important here is to previously set a temperature, sufficient to melt the filament before commanding the extruder. Klipper protects your extruder for temperatures below 180, but you could still apply strain to the nozzle, filament and extruder gears if you don't follow this advice.


### Z-Offset Adjust

It is not rare that you want to trim your Z-Offset to improve the first layer quality. This can be done by the following steps:
- Press the **[All]** button to recalibrate the motion system
- The row below the extruder contains a set of buttons:
    - 0.005, 0.01, 0.025 and 0.05 step size selection
    - Z-Offset up
    - Z-Offset down
    - Save Z-Offset
- Apply the necessary movement to the Z-offset and save when you are done

A detailed guide can be found on this article: [Interactive Z‐Offset Calibration Guide](Interactive-Z‐Offset-Calibration-Guide).


### Change Motion system while printing

Note that the control at the bottom can be used to modify the ratio of the motion system for a running job. The ratio will override the values programmed by your slicer, like:
- Speed rate
- Extrusion rate
- Pressure advance and smoothing


### Finalizing the motion system

After you use the motion system, press the **[Motors Off]** button to release all Motors. This will reduce power consumption to the minimum.


## Command Console

Klipper allows you to interact using a console:

![Console](images/console-fs8.png)

You can type a command to be executed.

Also, every command the printer receives when you operate the available tools, is displayed on this console.


## Bed Mesh

When you calibrate your bed mesh, using the printer panel you cannot check the results. **Fluidd** allows you to check the results, by clicking the bed mesh page on the tool bar at the left side:

<img src="images/bed-mesh-fs8.png" style="width:100%; height:auto;">

For printers having calibration wheels, this is a good place to perfect your print bed.

Look at the graph and tight the corner that are too high and release the corner that is too low.

Do this in quarter turns and repeat the bed-mesh calibration using the printer panel. Refresh this page when ready and repeat until you get an almost perfect planar print bed.

**Tip:** I start with the bed level calibration described in [Adjusting Bed Level Screws](Adjusting-Bed-Level-Screws) article. Then I use this tool (and patience) to obtain perfection. IMHO, the human *sense and feeling*, when trained, will work better than the automated tool, which looks just for 4 spots, and produce a more planar surface. Your brain can approximate the planar concept naturally and you will learn the locations of your print bed that you should avoid. There is no perfect print bed, specially on *bed slingers*.

**Warning:** Changing your bed screws may affect Z-Offset calibration, described before. If you want perfection you will to apply a *successive refinement* procedure by tuning and repeating calibration for both tools.


### Bonus Feature

This Tool has an additional bonus feature, which are called **Endstops** and **Runout Sensors**.

The first is very useful when you are testing your Z-Probe: You can manually check it if it's working. For example, you can turn your Z-screws down and by periodically clicking the tool, check when a detection happens.

The second show the state of the filament sensor.

So, after reconnecting cables, it is a good advise to check here if functionality is working as expected.


## Settings Files

Advanced configuration can be performed through this tool. Click the Settings at the toolbar on the left o obtain an image like this:

<img src="images/settings-page-fs8.png" style="width:100%; height:auto;">

The main configuration file is the `printer.cfg` and should be edited with care, since you can brick your printer if you apply invalid settings. Note that the printer creates backup copies every time a setting changes, for disaster recovery.  
Just open the desired configuration from the history and use Copy+Paste to transfer settings to `printer.cfg`.

Use the **&#8942;** button on the top right corner and choose the option to restart Klipper to apply changes.
