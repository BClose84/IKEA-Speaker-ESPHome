
# 🔌 Wiring and GPIO Pinout

> Hardware configuration based on firmware V0.15.4.

## ESP32-S3

- Board: ESP32-S3-DevKitC-1
- Flash: 16 MB
- PSRAM: 8 MB (Octal, 80 MHz)
- Framework: ESP-IDF

## Digital audio interface — I²S

| Signal | ESP32-S3 |
| :--- | :---: |
| LRCLK / WS | GPIO4 |
| BCLK | GPIO5 |
| DATA OUT | GPIO6 |

Audio configuration:

- Sample rate: 44.1 kHz
- Channels: Stereo
- I²S configuration: 32-bit
- Media source resolution: 16-bit
- Supported streaming codecs: PCM and FLAC

The I²S pins are placed in a high-impedance state
when the amplifier is powered off.

## AD82178 amplifier control — I²C

| Signal | ESP32-S3 |
| :--- | :---: |
| SCL | GPIO7 |
| SDA | GPIO8 |
| Power enable | GPIO9 |

| Parameter | Value |
| :--- | :--- |
| I²C controller | I2C_NUM_0 |
| Device address | 0x21 (7-bit) |
| Bus frequency | 50 kHz |
| Internal pull-ups | Disabled |
| Power enable | Active HIGH |

The amplifier is initialized only when required.
The firmware checks the I²C bus before attempting
communication.

## Rotary encoder

| Signal | ESP32-S3 |
| :--- | :---: |
| Channel A | GPIO10 |
| Channel B | GPIO11 |
| Push button | GPIO12 |

Internal pull-up resistors are enabled.

The encoder direction can be reversed by swapping
GPIO10 and GPIO11 in the firmware configuration.

## Original buttons

| Button | ESP32-S3 |
| :--- | :---: |
| Front button | GPIO13 |
| Rear Bluetooth button | GPIO14 |

Both buttons are active LOW, with internal pull-ups
and 25 ms software debounce.

## Original LEDs

| LED | ESP32-S3 |
| :--- | :---: |
| White | GPIO15 |
| Red | GPIO16 |

- PWM frequency: 5 kHz
- Original 1 kΩ resistors retained

## DS3231 real-time clock

| Signal | ESP32-S3 |
| :--- | :---: |
| SDA | GPIO18 |
| SCL | GPIO21 |

| Parameter | Value |
| :--- | :--- |
| I²C controller | I2C_NUM_1 |
| Device address | 0x68 |
| Bus frequency | 100 kHz |

The RTC uses a dedicated I²C bus, independent
of the original audio amplifier.

The RTC stores time in UTC. Local time and daylight
saving time are managed by the firmware.

## Internal RGB LED

| Signal | ESP32-S3 |
| :--- | :---: |
| WS2812 DATA | GPIO48 |

Some ESP32-S3 board revisions use GPIO38 instead.

## PCB connection points

Detailed soldering points and PCB pictures
will be added in a future update.

## ⚠️ Important

Do not connect the ESP32 directly to an unknown
power rail.

Verify voltage levels, grounding, signal isolation
and PCB revision before making any connections.
