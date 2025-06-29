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


# Appendix: Original Supplier Links

My advice for improved noise reduction, is to buy from other suppliers. For example, I bought a 
Sunon MagLev KDE2404PKVX, which produces a lower frequency noise than the original and reduces the noise level quite a lot. The single only issue is that the auto start circuit of this unit does not allow PWM control. So you can only run it at 100%.

The intentionof this section is to provide consistent specification for the factory default parts, since specification from sites like AliExpress are at the most, very poor.

Although I found the supplier, the exact part numbers didn't match. So I am unable to define if these are ball or sleeve bearing models. It could be a case that a special batch was made for Artillery. 


## Heatbreak fan (XD3010D24M)

Link: [http://www.lxsfan.com/?products_87/438.html](http://www.lxsfan.com/?products_87/438.html)

Buy: [https://eu.artillery3d.com/products/x4-pro-3010-heatsink-block-fan](https://eu.artillery3d.com/products/x4-pro-3010-heatsink-block-fan)

- Bearing System: Unknown (possibly dual ball)
- VDC: 24V
- A: 0.10
- RPM: 9000 (M-Model)
- Air Flow: 4.3 CFM
- Air Pressure: 4.3 mmH2O
- Noise Level: 27 dBA
- Weight: 8.5g

### Gdstime Alternative (GDA3010)

Link: [http://gdstime.com/pro1/62.html](http://gdstime.com/pro1/62.html)

Buy: Search AliExpress

- Bearing System: Dual Ball
- VDC: 24V
- A: 0.06
- RPM: 12000 (M-Model)
- Air Flow: 4.7 CFM
- Air Pressure: 11.9 mmH2O
- Noise Level: 27.5 dBA
- Weight: 8g



## Main board fan (XD4020D24M)

Link: [http://www.lxsfan.com/?products_87/445.html](http://www.lxsfan.com/?products_87/445.html)

Buy: [https://eu.artillery3d.com/collections/accessories](https://eu.artillery3d.com/collections/accessories)

- Bearing System: Unknown (possibly dual ball)
- VDC: 24V
- A: 0.09 (lxs) / 0.10 (Artillery)
- RPM: 8000 (D-Model)
- Air Flow: 8.5 CFM
- Air Pressure: 6.8 mmH2O
- Noise Level: 33 dBA
- Weight: 29g

### Sunon Alternative (KDE2404PKVX)

Link: [http://www.lxsfan.com/?products_87/445.html](http://www.lxsfan.com/?products_87/445.html)

**WARNING!** No PWM support. Set `fan_speed: 1.0` in `printer.cfg`.

- Bearing System: VAPO
- VDC: 24V
- A: 0.064
- RPM: 8200
- Air Flow: 10.8 CFM
- Air Pressure: 6.8 mmH2O
- Noise Level: 27.5 dBA
- Weight: 31g



## Part Cooling (EFC-05C-24H)

Approximate Link: [http://www.hxrfan.com/en/product/620.html](http://www.hxrfan.com/en/product/620.html) (Contains a table to decode the part number)

Buy: [https://eu.artillery3d.com/products/x4-5015-blower-fan](https://eu.artillery3d.com/products/x4-5015-blower-fan)

- Bearing System: Dual Ball
- VDC: 24V
- A: ?
- RPM: ?
- Air Flow: ? CFM
- Air Pressure: ? mmH2O
- Noise Level: ? dBA
- Weight: ?


### Part Cooling (GDB5015)

Approximate Link: [http://gdstime.com/list_45/73.html](http://gdstime.com/list_45/73.html)

- Bearing System: Ball
- VDC: 24V
- A: 0.14
- RPM: 8000
- Air Flow: 5.43 CFM
- Air Pressure: 355 mmH2O
- Noise Level: 48 dBA
- Weight: 28g

