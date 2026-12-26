
# 🔧 Hardware

## Design philosophy

The main objective of this retrofit is to preserve
as much of the original IKEA hardware as possible.

Instead of replacing the complete audio electronics,
an ESP32-S3 is used to control the original amplifier
and provide new smart speaker functionality.

## Original hardware retained

- Original enclosure
- Original speaker
- Original power supply
- AD82178 digital audio amplifier
- Physical buttons
- Rotary encoder
- Status LEDs

## Additional hardware

| Component | Purpose |
| :--- | :--- |
| ESP32-S3-N16R8 | Main controller |
| DS3231 | Real-time clock |
| DC/DC converter (18V to 5V) | ESP32-S3 power supply |
| 2 × 1 kΩ resistors | LED current limiting |
| Connecting wires | PCB interfaces |

## System architecture

```mermaid
flowchart TD
    HA[Home Assistant] <-->|Wi-Fi| ESP[ESP32-S3]
    MA[Music Assistant] -->|Wi-Fi| ESP
    RADIO[Internet Radio] --> ESP
    RTC[DS3231 RTC] <-->|I2C| ESP
    BTN[Original buttons and encoder] --> ESP
    ESP --> LED[Original LEDs]
    ESP -->|I2S Audio| AMP[AD82178]
    ESP -->|I2C Control| AMP
    ESP -->|Amplifier control| AMP
    AMP --> SPK[Original speaker]
```

## Original audio electronics

The original PCB uses a Telink TLSR9527 SoC
and an AD82178 digital audio amplifier.

The retrofit uses the following interfaces:

- I2S for digital audio transmission
- I2C for amplifier configuration
- GPIO for amplifier power control

## Documentation

Detailed PCB analysis, wiring instructions and
amplifier configuration will be published progressively.

## ⚠️ Safety

Disconnect the speaker from mains power before
performing any hardware modification.

This modification is performed at your own risk.
