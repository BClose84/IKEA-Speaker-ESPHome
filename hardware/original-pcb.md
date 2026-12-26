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

## Related documentation

- [Hardware overview](README.md)
- [Wiring and GPIO pinout](wiring.md)
