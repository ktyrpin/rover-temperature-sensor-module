# Rover Temperature Sensor Module

A two-layer PCB for monitoring temperature on a rover over I²C. A single four-pin connector carries 3.3 V power, ground and both bus signals. The TMP117 uses the fixed 7-bit address `0x48`.

![KiCad 3D view of the 36 × 24 mm TMP117 module](images/pcb-render.png)

**Rev 1.0** · [KiCad project](rover-temperature-sensor-module.kicad_pro) · [Schematic](rover-temperature-sensor-module.kicad_sch) · [PCB layout](rover-temperature-sensor-module.kicad_pcb) · [TMP117 datasheet](https://www.ti.com/lit/ds/symlink/tmp117.pdf)

## J1 pinout

With the title upright and J1 on the left, count down from the square pad.

| Pin | Label | Controller connection |
| --- | --- | --- |
| 1 | 3V3 | Regulated 3.3 V |
| 2 | GND | Common ground |
| 3 | SDA | I²C data |
| 4 | SCL | I²C clock |

Both lines have 4.7 kΩ pull-ups to 3.3 V. Check the combined resistance if the host also has pull-ups. ADD0 connects to ground. ALERT is unused.

## Parts

| Reference | Part | Package |
| --- | --- | --- |
| U1 | TI TMP117, DRV variant | WSON-6, 2 × 2 mm |
| C1 | 100 nF ceramic | 0805 |
| R1, R2 | 4.7 kΩ each | 0805 |
| J1 | Vertical 1 × 4 header | 2.54 mm pitch |

## PCB and assembly

- Two copper layers. Signals and supply run on the front. Three vias connect the sensor and bypass capacitor to the rear ground plane.
- Four 2.2 mm unplated holes for M2 hardware, 30 × 18 mm center spacing. Each center is 3 mm from its two nearest edges.
- Match U1 pin 1 to the corner marker. The exposed pad is electrically floating. The standard footprint includes paste apertures for it. For best accuracy TI recommends leaving the center pad unsoldered. Omit those apertures when ordering a stencil for that assembly option.
- Mount away from heat sources if measuring ambient temperature. The sensor responds to board temperature as well as air temperature.

## First power-up

1. Check for a short between 3V3 and GND before applying power.
2. Connect a 3.3 V I²C host and scan for 0x48.
3. Allow the first conversion to finish. Read two bytes from register 0x00, most significant byte first. Interpret the result as a signed 16-bit integer and divide by 128 for °C. For example, 0x0C80 gives 25 °C.

## Verification

Open the project in KiCad 10. Revision 1.0 passed the schematic electrical checks and PCB design rule checks in KiCad 10.0.8, with no unrouted connections or schematic mismatches. Physical testing is pending.
