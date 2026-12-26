# Original IKEA NATTBAD PCB

## PCB identification

The original IKEA NATTBAD speaker uses a custom PCB combining the Bluetooth controller, digital audio amplifier, power management and user interface.

| Parameter | Description |
|---|---|
| PCB reference | KT-NATTBAD-S002-V00 |
| Hardware revision | HW-V00 |
| PCB date marking | 2024-09-06 |
| Bluetooth SoC | Telink TLSR9527 |
| Digital audio amplifier | AD82178 |

## Original PCB – Front side

<img src="../images/original-pcb-front.png" width="650">

The front side contains the original user interface, including the rotary encoder, push button and status LED.

## Original PCB – Rear side

<img src="../images/original-pcb-rear.png" width="900">

The rear side contains the main electronic components, power management circuitry, Bluetooth antenna and audio amplifier.

## Main components

| Reference | Component | Function |
|---|---|---|
| U1 | TLSR9527 | Original Bluetooth controller |
| U6 | AD82178 | Digital audio amplifier |
| L5 / L6 | Inductors | Audio output filtering |
| CN1 | Speaker connector | Audio output |

## Available test points

| Marking | Function |
|---|---|
| SDA | I²C data |
| SCL | I²C clock |
| 18V | Power supply test point |
| 3V3 | 3.3 V test point |
| SP+ | Positive speaker output |
| SP- | Negative speaker output |

## Reverse engineering

The objective of this project is to replace the original Bluetooth controller with an ESP32-S3 while retaining the original amplifier, power supply, speaker and physical controls.

The original PCB is reused to minimize hardware modifications and preserve the original appearance of the speaker.

## PCB modifications

To replace the original Telink Bluetooth controller with an ESP32-S3, a total of 14 SMD components must be removed from the original PCB:

- 13 SMD resistors.
- 1 component (BD8, presumed ferrite bead).

Eleven of the exposed solder pads are reused as connection points. Three additional connections are made directly to the existing PCB test points.

### Modification overview

<img src="../images/original-pcb-rear-annoted.png" width="1000">

### Annotation legend

- **Red rectangle:** SMD component to be removed.
- **Solid red square:** solder pad to be reused as a wire connection point.
- **Number:** component identification in the table below.
- **Red rectangle without a solid square:** component to be removed without connecting a wire.

### Components to remove

| No. | PCB reference | Signal | ESP32-S3 GPIO |
|---:|---|---|---|
| 1 | R52 | Front button | GPIO13 |
| 2 | R10 | Red LED | GPIO16 |
| 3 | R11 | White LED | GPIO15 |
| 4 | R38 | Rotary encoder switch | GPIO12 |
| 5 | R7 | Rear Bluetooth button | GPIO14 |
| 6 | R36 | I²S BCLK | GPIO5 |
| 7 | R37 | I²S DATA | GPIO6 |
| 8 | R29 | I²S LRCLK | GPIO4 |
| 9 | R33 | Amplifier enable | GPIO9 |
| 10 | R31 | Isolation only | Not connected |
| 11 | R16 | Isolation only | Not connected |
| 12 | BD8 | Isolation only | Not connected |
| 13 | R35 | Rotary encoder A | GPIO10 |
| 14 | R9 | Rotary encoder B | GPIO11 |

### Additional test point connections

| PCB test point | Signal | ESP32-S3 GPIO |
|---|---|---|
| TP SCL | I²C clock | GPIO7 |
| TP SDA | I²C data | GPIO8 |
| TP GND | Common ground | GND |

### Modification procedure

1. Disconnect the speaker from mains power.
2. Remove the 14 SMD components identified in the annotated picture.
3. Clean the exposed solder pads.
4. Solder the wires to the pads indicated by the solid red squares.
5. Connect the I²C signals and ground to the corresponding test points.
6. Connect the wires to the ESP32-S3 according to the wiring table.
7. Check continuity and verify that there are no short circuits before applying power.

### Important precautions

- Do not bridge the pads of removed components.
- Only use the solder pads indicated in the annotated picture.
- Do not connect any wires to R31, R16 or BD8.
- Avoid excessive heat when removing SMD components.
- Ensure a common ground between the ESP32-S3 and the original PCB.
- Verify the ESP32-S3 power supply and signal voltage levels before powering the modified board.
- Install a new 1 kΩ series resistor between GPIO15 and the R11 solder pad, and between GPIO16 and the R10 solder pad.

### Related documentation

- [Hardware overview](README.md)
- [Wiring and GPIO pinout](wiring.md)
  
