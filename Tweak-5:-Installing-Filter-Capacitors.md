# Tweak 5: Installing Filter Capacitors

*Reducing electrical noise for maximum Z-probe stability.*

## The Problem: Electrical "Ripple"

The print head on the Artillery X4 series is connected via a long ribbon cable. This cable is susceptible to electromagnetic interference (EMI) and voltage ripples, especially when the high-current heaters for the bed and nozzle are active. This "noise" can cause the inductive sensor to trigger prematurely or inconsistently.

## The Solution

By adding two types of capacitors in parallel with the sensor's power supply, we can "clean" the signal:

1. **Electrolytic Capacitor:** Acts as a small reservoir to handle sudden voltage drops (current spikes).
2. **Ceramic Capacitor:** Filters out high-frequency noise that the electrolytic capacitor is too slow to catch.

## Required Materials

- **1x 100µF to 220µF Electrolytic Capacitor** (Rated for 25V or higher).
- **1x 0.1µF (100nF) Ceramic Capacitor**.
- Soldering iron and fine-gauge solder.
- Heat shrink tubing or electrical tape.

## Step-by-Step Installation

### 1. Identify the Sensor Pins

Open the print head cover and locate the connector for the **Baolsen N3F-H4NB** (or compatible) proximity sensor. You need to identify the **VCC (Positive)** and **GND (Ground)** wires.

> 
> **Warning:** Double-check your printer’s specific wiring diagram before soldering, as colors can vary between batches.

### 2. Preparing the Capacitors

Solder the ceramic capacitor and the electrolytic capacitor in parallel.

- **Crucial:** Electrolytic capacitors are polarized. The negative side (usually marked with a stripe) must go to **GND**, and the positive side to **VCC**.
- Ceramic capacitors are not polarized and can be oriented either way.

### 3. Soldering to the Print Head Board

You can either solder the capacitors directly to the pins on the back of the print head PCB or splice them into the sensor's wiring harness.

- Ensure the solder joints are "shiny" and solid (no cold joints).
- Keep the leads as short as possible to minimize the "antenna effect" which can pick up more noise.

### 4. Insulating and Securing

Use heat shrink tubing to ensure no exposed metal can touch the printer's frame or other components. Secure the capacitors with a small dab of hot glue or a zip-tie so they do not vibrate during high-speed printing.

* * *

## Expected Outcome

After installing the capacitors, you should see a reduction in the "Standard Deviation" during your **Phase 3** tests. In my testing, this modification alone accounted for a **7% increase in repeatability**, narrowing the gap between the inductive sensor and a mechanical probe.