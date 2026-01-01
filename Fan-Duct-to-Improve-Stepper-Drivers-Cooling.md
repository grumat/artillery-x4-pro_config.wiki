This article describes a simple modification that improves stepper drivers cooling.

# Introduction

On the [Fan Noise Reduction](Fan-Noise-Reduction) article I describe a way to configure your main-board fan to use PWM and reduce its speed, reducing the noise of this element. One of the problems with this is that you could overheat the stepper drivers.  
If you look at how this fan is mounted, you will noticed it targets the four heat spreading elements mounted over the four drives (X, Y, Z and E).

So I deigned a fan duct that will concentrate the air flow to accomplish an optimized heat dissipation. As a second target, the eMMC and the Host CPU, which aren't so critical.


# Some Characteristics

Lets present some pictures of the part and describe its functionality.

This is the perspective of the air entry:

![fan-duct-model-1.jpg](images/fan-duct-model-1.jpg)

The fan guide embraces the fan, like a glove and concentrates the air directly to the heat spreads of the drivers.

At least in my printer a wifi cable is glued to one of the heat spreads. SO I provide a cable passage for it (and hopefully matches every other case):

![fan-duct-model-2.jpg](images/fan-duct-model-2.jpg)

On the next picture you see the perspective of the air output relative to the Host CPU. This is not covered, so it can still dissipate naturally, since the fan works only during print, while the CPU works without interruption:

![fan-duct-model-3.jpg](images/fan-duct-model-3.jpg)

> By the way, according to the specification, this CPU works up to 125°C and the max readings I've seen was 90°C, without fan.

One particular detail you will notice on the next picture, from the perspective of the Fan. The duct has an internal guide that concentrates more air flow to the stepper drivers:

![fan-duct-model-4.jpg](images/fan-duct-model-4.jpg)


# Printing the Part

The parts can be downloaded in one of the following sources:
- [github repository](https://github.com/grumat/artillery-x4-pro_config/tree/main/models)
- [Sourceforge repository](https://sourceforge.net/p/artillery-sw-x4-klipper-images/code/ci/master/tree/models/)
- [Printables](https://www.printables.com/model/1330681-artillery-sw-x4-main-board-fan-duct)
- [Thingiverse](https://www.thingiverse.com/thing:7068639)

Use PETG or even PLA with your preferred slicer. The best is to print it upside down. You will need some supports.


## Damping Noise

Since we are trying to reduce noise, here is an opportunity to reduce any undesired vibration.

So, I covered some self-adhesive fabric sheet, like in the pictures:

![fan-duct-dampening-1.jpg](images/fan-duct-dampening-1.jpg)

And also in the internal side:

![fan-duct-dampening-2.jpg](images/fan-duct-dampening-2.jpg)


# Installation

The following picture shows the fan from its air input. In my printer I've noticed that the screws used on the factory are a bit longer than needed, exposing a reasonable amount of its thread:

![fan-duct-fixing%20screws.jpg](images/fan-duct-fixing%20screws.jpg)

You have to use two nuts that fits here for the fixing.

The next picture shows the mounted duct:

![fan-duct-installing.jpg](images/fan-duct-installing.jpg)

And from the perspective from the exits:

![fan-duct-exits.jpg](images/fan-duct-exits.jpg)

Motor drivers are completely covered, while the host CPU is still free to cool without fan, useful when printer is not doing any print job.


