# AE86 Automotive Gauge

A custom ESP32 gauge for my 1985 Toyota Corolla GT-S (AE86). It reads coolant temperature, oil temperature, oil pressure and battery voltage, and shows them on a retro-style LCD.

![Final V1 gauge on the dash while driving](images/gauge-v1-final.jpg)
*Final V1: mounted in the dash on the road, reading 172 °F (77.8 °C) oil temperature.*

https://github.com/user-attachments/assets/f0b35996-68c7-4380-aa4c-275ad9573e46

*The gauge live on the dash.*

> **About the source code:** this gauge is being developed toward a product, so its firmware and PCB files are kept private. I am happy to walk through the design in an interview.

## What I built

- **Custom PCB in KiCad.** I designed the schematic and layout, then hand-soldered and wired the board myself.
- **Analog front end** that brings automotive signals into the 3.3 V range of a 16-bit ADS1115 ADC (I2C).
- **Calibration** of both temperature senders against water-bath and bench measurements.
- **Bench testing and debugging** of the board and the wiring harness.
- **Firmware** for the ESP32, developed with AI-assisted coding using ChatGPT.

## Build photos

| | |
|---|---|
| ![PCB 3D view in KiCad](images/pcb-kicad-3d.jpg) | ![Fabricated PCB](images/pcb-fabricated.jpg) |
| My PCB layout in KiCad's 3D viewer | The fabricated board, before assembly |
| ![Assembled board in its enclosure](images/pcb-assembled-enclosure.jpg) | ![Calibration bench](images/calibration-bench.jpg) |
| Assembled board in its 3D-printed enclosure, with the buck converter and sensor connectors (my earlier perfboard prototype is behind it) | Calibration bench: temperature sender in a water bath, wired to an ESP32 on a breadboard |
| ![Gauge during installation](images/gauge-in-car.jpg) | |
| Testing in the car during installation, before the dash mount | |

## Hardware

| Part | Role |
|---|---|
| ESP32 Dev Module | Main controller |
| ADS1115 (16-bit ADC, I2C address 0x48) | Reads all four sensors |
| ILI9341 320x240 LCD (SPI) | Display |
| Buck converter | Vehicle 12 V to 5 V board power |
| ZHSYMX NTC senders (x2) | Coolant and oil temperature |
| 0-100 PSI three-wire sender | Oil pressure (0.5-4.5 V output) |

### Signal conditioning

| ADC input | Sensor | Circuit |
|---|---|---|
| A0 | Coolant temperature | 10 kΩ pull-up to 3.3 V, thermistor to ground |
| A1 | Oil temperature | 10 kΩ pull-up to 3.3 V, thermistor to ground |
| A2 | Oil pressure | 10 kΩ / 22 kΩ divider: the ADC sees 22/32 of the sender output (4.5 V becomes 3.09 V) |
| A3 | Battery voltage | 47 kΩ / 10 kΩ divider: the ADC sees 1/5.7 of the battery (12 V becomes 2.1 V) |

## Calibration

The temperature senders are NTC thermistors: their resistance falls as they heat up. I measured them in a water bath from 70 to 139 °F and at room temperature (64.7 and 65.1 °F), then built a lookup table from resistance to temperature. Interpolating in log(resistance) between measured points matches every measurement exactly; a three-coefficient Steinhart-Hart fit was off by about 1.8 °F at the cold end. Above 139 °F the reading is an extrapolation and is flagged as an estimate.

## Firmware

![Gauge display design preview](images/gauge_design_preview.png)
*Oil-temperature screen design.*

An Arduino sketch built with the ESP32 Arduino core and the Adafruit GFX and ILI9341 libraries. It was written with ChatGPT from my requirements, and I tested it on the hardware. Features:

- Samples all four ADC channels without blocking, checks each I2C transfer, and shows fault, stale and out-of-range states instead of wrong numbers.
- Retro oil-temperature gauge screen; other screens include coolant, pressure, a combined view and animated idle themes.
- Time Attack mode records runs as numbered CSV files in flash and exports them over USB serial.

## Version 2 (in design)

A dual-controller redesign: an ESP32 main board for sensors and OBD2 diagnostics over CAN and K-Line, and a 5-inch ESP32-S3 touchscreen linked by UART, with on-board regulation, input protection and microSD logging. Nothing in V2 is built or tested yet.

## Limitations

- The battery-sense input has resistors but no dedicated transient clamp, so V1 is not protected against automotive voltage spikes. V2 addresses this.
- Temperature accuracy is only established between about 65 and 139 °F.
