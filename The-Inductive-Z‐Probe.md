# The Inductive Z-Probe

This is the _Achilles tendon_ of this printer. According to the specification, an inductive proximity sensor has repeatability error of 0.04 mm, while a BL-Touch sensor achieves a 10 factor improvement.

Klipper documentation says the following: _If the results of the test show a range value that is greater than 25 microns (.025mm) then the probe does not have sufficient accuracy for typical bed leveling procedures._

So, every printer that uses a inductive proximity sensor will not produce consistent Z-offsets.

TODO