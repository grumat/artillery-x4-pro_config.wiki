This article covers some settings that helps reducing noise.

## Changes History:

| Date       | Changes Description |
|------------|---------------------|
| 2025-06-19 | Main-board and cold end fan pins were swapped. |


# General Information

Fans are used to reduce temperatures on your printer. I have the feeling that these printers use too powerful fans. For example, Artillery released a new hot end, which seems not to have such a big heat-sink as the original one. Besides the original uses a black aluminum, which is known for improved thermal dissipation.

The chances that I had to touch the cold end heat-sink was clear to me that it is barely warm. 

So, I am pretty sure that we can reduce the speed to benefit from reduced noise levels.


## A Fan Channel for the Main Board

The first suggestion is to print a fan channel for your main board. This channel concentrates the air flow over the step motor drivers, increasing cooling efficiency.

![fan-channel.jpg](images/fan-channel.jpg)

Print this using PETG or even PLA. It should attach to your 40x40x20 mm fan that cools the main board. 

There are two ways to fix it:
- In my printer the original screws are long enough to use two nuts to hold the model into place. 
- Alternative is to use at least two self tapping screw for plastic use. One at each side. The model provides 4 holes, but just two proved to be enough.


# Important information

The fan responsible for blowing the heat on the cold end is crucial for your print performance. If this part fails you will get a terrible clog on your hot-end that is almost impossible to clean. 

One common mistake is to turn your printer off after the part is done. You cannot do this, because if the heat melts filament inside the cold end then you are done.

Make sure to check this fan periodically for dust. Because it is tiny fan, it tends to rapidly accumulate dust. Keep it clean!


# Applying Changes

## Mainboard Fan

Use the [fluidd web interface]((Fluidd-Access)) to edit your `printer.cfg` file.

- Locate the `[heater_fan fan2]` section; This is the one having `pin: PC9`. 
- Rename it to `[heater_fan mainboard_fan]`. 
- Update the comment at the start of the section with `#fan for main board`.
- Add a `fan_speed: 0.8` line.

The final result should look like this:

```ini
#fan for main board
[heater_fan mainboard_fan]
pin: PC9
shutdown_speed: 1
fan_speed: 0.8
```

> *Note that the default settings for this fan assigns the extruder with this fan, which does not makes much sense at all. For an optimized approach look at the* [Smarter Mainboard Fan Controller](Smarter-Mainboard-Fan-Controller) *article.*

## Heatbreak Cooling Fan

Use the [fluidd web interface]((Fluidd-Access)) to edit your `printer.cfg` file.

- Locate the `[heater_fan fan0]` section; This is the one having `pin: PC7`. 
- Rename it to `[heater_fan heatbreak_cooling_fan]`. 
- Update the comment at the start of the section with `#fan for cold end`.
- Add a `fan_speed: 0.9` line.  
  *If you print only in PLA and PETG you can reduce this even more, like `fan_speed: 0.8`.*

The final result should look like this:

```ini
#fan for cold end
[heater_fan heatbreak_cooling_fan]
pin: PC7
shutdown_speed: 1
heater_temp: 45.0
fan_speed: 0.9
```

# Fluidd Interface

Notice that I changed the name stored in brackets. This way, **fluidd** will show friendlier names on the web interface:

![renamed-fans.jpg](images/renamed-fans.jpg)

