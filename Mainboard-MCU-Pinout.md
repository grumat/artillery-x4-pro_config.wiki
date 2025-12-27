# Mainboard MCU Pinout

This article describes MCU pinout of the Artillery Sidewinder X4 pro/plus 3D printers.


## Official Diagram

This is the official pinout map of the Artillery SideWinder X4 series:

![main-board-pinout.jpg](images/main-board-pinout.jpg)


## STM32F402RT6 Pin List

For an alphabetical list, see the following table:

| Pin  |   Label    | Description                                   |
|------|:----------:|-----------------------------------------------|
| PA0  | TB         | Heater Bed Thermistor (NTC)                   |
| PA1  | TE         | Extruder Thermistor (NTC)                     |
| PA2  |            | Unused pin 16                                 |
| PA3  | LED        | Neopixel LED                                  |
| PA4  | FAN 1      | Part Cooling Fan                              |
| PA4  | FAN 3      | Dual part cooling fan extension (not used)    |
| PA5  | IO01/EDIAG | Extruder driver DIAG signal (not used)        |
| PA6  | FDET       | Filament Detection                            |
| PA7  | HE0        | Hotend heater                                 |
| PA8  | Z+         | Probe / 24V protected input                   |
| PA9  | TX1        | RS232 Klipper connection (alt)                |
| PA10 | RX1        | RS232 Klipper connection (alt)                |
| PA11 | USB/DM     | Chip Select of TF/MMC Card                    |
| PA12 | USB/DP     | Chip Select of TF/MMC Card                    |
| PA13 | SWDIO      | SWD                                           |
| PA14 | SWCLK      | SWD                                           |
| PA15 | Z:DIR      | Z-Axis driver DIR signal                      |
| PB0  | E:EN       | Extruder driver EN signal                     |
| PB1  | E:STEP     | Extruder driver STEP signal                   |
| PB2  | E:DIR      | Extruder driver DIR signal                    |
| PB3  |            | Unused pin, possibly SWO                      |
| PB4  |            | Unused pin, JTAG reset                        |
| PB5  | Y:UART     | Y-Axis driver UART signal                     |
| PB6  | Y:DIR      | Y-Axis driver DIR signal                      |
| PB7  | Y:STEP     | Y-Axis driver STEP signal                     |
| PB8  | Y:EN       | Y-Axis driver EN signal                       |
| PB9  | X:UART     | X-Axis driver UART signal                     |
| PB10 | HB         | Print bed heater                              |
| PB12 | TF:CS      | Chip Select of TF/MMC Card (SPI2)             |
| PB13 | TF:SCK     | Clock for TF/MMC Card (SPI2)                  |
| PB14 | TF:MISO    | Master In/Slave Out of TF/MMC Card (SPI2)     |
| PB15 | TF:MOSI    | Master Out/Slave In of TF/MMC Card (SPI2)     |
| PC4  | Z:UART     | Z-Axis driver UART signal                     |
| PC5  | E:UART     | Extruder driver UART signal                   |
| PC6  | TF:DET     | TF/MMC card detection (SPI2)                  |
| PC0  | X-/XDIAG   | Sensorless Homing / Endstop for the X stepper |
| PC1  | Y-/YDIAG   | Sensorless Homing / Endstop for the Y stepper |
| PC2  | Z-         | Endstop for the Z stepper (not used)          |
| PC3  | IO0/ZDIAG  | (not used)                                    |
| PC4  | Z:UART     | Z-Axis driver UART signal                     |
| PC7  | FAN 0      | Heat-break Fan                                |
| PC9  | FAN 2      | Mainboard Fan                                 |
| PC10 | Z:STEP     | Z-Axis driver STEP signal                     |
| PC11 | Z:EN       | Z-Axis driver EN signal                       |
| PC13 | X:DIR      | X-Axis driver DIR signal                      |
| PC14 | X:STEP     | X-Axis driver STEP signal                     |
| PC15 | X:EN       | X-Axis driver EN signal                       |
| PD2  |            | Unused pin 54                                 |

