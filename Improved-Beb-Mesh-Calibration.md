# Summary

In the current firmware, calibration settings is adjusted to a 36 point matrix. This is what you get when using the control panel on the printer.

Some of the marketing sheets talk about 9x9 mesh and probably an overkill for this bed size. But if you want to use a finer grained bed mesh you can change a simple line to activate the feature.


# Procedure

To Change this option do the following:
- Open the *fluidd* web interface 
- Select the edit file configuration
- Select and edit the `printer.cfg` file
- Search the `[bed_mesh]` section
- A couple of lines below, the modify the value of the `probe_count` key to 9,9
- Reboot Klipper

The file should look like this:
```ini
[bed_mesh]
speed:120
horizontal_move_z:10
mesh_min:20,20
mesh_max:220,220
probe_count:9,9
algorithm:bicubic
bicubic_tension:0.2
mesh_pps: 2, 2
```

TIP: The amount of bed mesh points are increased with the option `mesh_pps`, which produces mathematical points using the configured `algorithm`.  
So, in most cases, the standard values are quite good.
