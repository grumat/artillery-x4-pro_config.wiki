This article shows a collection of photos of the internal circuits of the Artillery SideWinder X4 Pro.

The screws to open the bottom cover are marked on the picture:

![printer-bottom.jpg](images/printer-bottom.jpg)

> Note that two screws for the plastic front panel aren't required for this procedure.

Please note that a warranty seal is attached to the Stepper-Y:

![warranty-void.jpg](images/warranty-void.jpg)

This is a general view, after removing the bottom cover: 

![general-view.jpg](images/general-view.jpg)

At the top section you see the:
- AC socket module
- The Stepper Y motor.
    
At the center section:
- Left: Cabling for AC, stepper Y and the resonance compensation sensor,
- Center: The power supply
- Right: Cabling for the gantry and the heat bed.

At the bottom section:
- Main board
- Cooler

The next picture shown the AC cabling:

![ac-cabling.jpg](images/ac-cabling.jpg)

And a more detailed view of the wiring of the power module:

![power-supply-cabling.jpg](images/power-supply-cabling.jpg)

A detail of the AC input and the Stepper-Y:

![ac-input-steppery-detail.jpg](images/ac-input-steppery-detail.jpg)

This picture is a close look to the **heat bed cabling**:

![heat-bed-cabling.jpg](images/heat-bed-cabling.jpg)

On the left side of the main board we see connections for all fans and the gantry led strip:

![main-board-left.jpg](images/main-board-left.jpg)

> At the center of this image you see the SWD connection. This connector allows the *Serial Wire Debug* to access the STM32 chip in low level, using a ST-Link debug probe.

The next picture contains a lot of important stuff.

![main-board-stepper-cabling.jpg](images/main-board-stepper-cabling.jpg)

You can see:
- All stepper motors connectors right above each blue heat-sinks.
- The eMMC sit on a socket. Two screws keep it tight.
- At the right side near the cooler you have the WIFI chip in a shielded case. The thinblack cable right to it, is the antenna cable, which is routed to the antenna connector.
- The green heat-sink covers the main CPU which runs an Armbian Linux distributions and serves most Klipper computing stuff.
- On the bottom left, not so visible the STM32F402 MCU which is responsible for the time critical systems, for motion, heating and fans. It works as a slave, following all instructions sent by the main CPU.

Almost the same content as before, but another angle:

![main-board-top.jpg](images/main-board-top.jpg)

An additional detail here are the power cabling wires an polarity.

And a *solo* image of the main board is here:

![mainboard.jpg](images/mainboard.jpg)

Some interesting upgrades I see here:
- Additional USB port
- An Ethernet connector for direct network. I've observed that Linux shows a second IP address.

Detail of the installation of the **Resonance Compensation Sensor**:

![adx1-detail.jpg](images/adx1-detail.jpg)

> TODO


# Print Head Connectors

Because many connecors have the same size it is possible to accidentally swap them. This picture shows the function of each connector:

![ph-pcb-connectors.jpg](images/ph-pcb-connectors.jpg)
