# Summary


When filament runs out, printer runs the `PAUSE` macro. The problem is that it just raises the gantry a couple of centimeters (Z-axis), resting directly over the printed part.  
Ideally, it should move the X axis to the purge area, since we don't want mess when loading filament and throwing purged plastic over the printed object.

To accomplish this, modify the `[gcode_macro PAUSE]` section of your `printer.cfg` file and add the line `G1 X-5 F6000` after the line `G90`.


# Configuration Section

It should look like this:

```ini
[gcode_macro PAUSE]
rename_existing: BASE_PAUSE
gcode: 
    {% set z = params.Z|default(20)|int %}                                                   
    {% set e = params.E|default(2.5) %} 
    SET_GCODE_VARIABLE MACRO=RESUME VARIABLE=zhop VALUE={z}                             
    SET_GCODE_VARIABLE MACRO=RESUME VARIABLE=etemp VALUE={printer['extruder'].target}                                              
    SAVE_GCODE_STATE NAME=PAUSE                                                                  
    M25                                                                              
    {% if (printer.gcode_move.position.z + z) < printer.toolhead.axis_maximum.z %}       
      G91
	    M83
	    G1 E-{e} F2100
      G1 Z{z} F900                                                                     
    {% else %}
      SET_GCODE_VARIABLE MACRO=RESUME VARIABLE=zhop VALUE=0
    {% endif %}
    SAVE_GCODE_STATE NAME=PAUSEPARK
    G90
    G1 X-5 F6000
    #G1 X0 Y0 F6000
	  #G1 E{e} F2100	
    SET_IDLE_TIMEOUT TIMEOUT=43200                                                       
```
