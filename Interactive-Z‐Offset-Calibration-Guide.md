The best way to calibrate your Z-Offset is to adjust it **live** while the printer is laying down its first layer. This allows you to see the immediate effect of your changes and dial in the "squish" perfectly.

### 1. Prepare the Calibration Print

We need a large, thin surface to give you enough time to make adjustments.

- **Open OrcaSlicer** (or your preferred slicer).
- **Add a Cube primitive.**
- **Resize the cube:** \* Disable proportional resizing (the lock icon).

    - Set **X** and **Y** to **70mm** (or larger, depending on your bed size).
    - Set **Z** to your initial layer height (usually **0.2mm**).
- **Slice and Print:** Send the file to your printer.

### 2. Live Tuning in Fluidd

Once the print begins and the nozzle starts the first layer:

1. Navigate to the **Tune** tab in the Fluidd interface.
2. Locate the **Z-Offset** section.
3. Use the `+` and `-` buttons (usually in increments of **0.01mm** or **0.05mm**) to move the nozzle.

    - **Too high:** The lines look like rounded cylinders and don't touch each other.
    - **Too low:** The nozzle "plows" through the plastic, creating rough ridges or transparent patches.
    - **Perfect:** The lines are flat and fused together with no gaps.

### 3. Saving Your Settings

Once you are happy with the layer, you must save the value to the printer's configuration.

> 
> **⚠️ Critical:** Before clicking **"Save Config"** (which restarts the firmware), ensure your nozzle has cooled down below **70°C**. (See the footnote on *Heat Creep* below for why).

* * *

### Pro-Tip: The Bed Mesh Trap

Bed Mesh calibration can sometimes interfere with finding your "true" Z-offset if the mesh is inaccurate. For the most consistent results, **disable your Bed Mesh** (clear the mesh) before doing this calibration. Once your Z-offset is perfect, re-run your Bed Mesh calibration.

* * *

## Footnote: Understanding Heat Creep

**Heat creep** occurs when heat from the "hot end" of your toolhead travels upward into the "cold end" (the cooling fins). In a healthy printer, the **heatsink fan** keeps the upper part of the extruder cool so the filament remains rigid until it hits the nozzle.

#### Why it happens during a Save/Restart:

When you click **SAVE\_CONFIG** in Fluidd, the printer's firmware restarts. During this brief window, the fans often turn off. If your nozzle is still at 200°C+, that heat will quickly "creep" up into the heatbreak because the cooling fan isn't blowing.

#### The Consequences:

1. **Premature Softening:** The filament inside the cooling fins becomes soft and "mushy."
2. **The Expansion Jam:** As the filament softens, it expands and sticks to the walls of the heatbreak.
3. **The "Difficult" Clog:** Unlike a standard nozzle clog, a heat creep clog is often located high up in the extruder. It can be extremely difficult to pull out (cold pull) and often requires a complete teardown of the toolhead to fix.

**Always wait for your nozzle to cool down before restarting your printer or saving configuration changes!**