# 🔌 Wiring and GPIO Pinout

> Hardware configuration based on firmware V0.15.4.

## ESP32-S3

- Board: ESP32-S3-DevKitC-1-N16R8
- Flash: 16 MB
- PSRAM: 8 MB (Octal, 80 MHz)
- Framework: ESP-IDF

## Power supply

The ESP32-S3 is powered from the original IKEA speaker power supply using a DC/DC step-down converter.

The input voltage is taken directly from the 18V test point on the original PCB.

### DC/DC converter connections

| Original PCB | DC/DC converter |
| :--- | :--- |
| TP 18V | IN+ |
| TP GND | IN- |

| DC/DC converter | ESP32-S3 |
| :--- | :--- |
| OUT+ (5V) | 5V |
| OUT- | GND |

### Components

- Original IKEA power supply (approximately 18V DC).
- DC/DC step-down converter (18V to 5V).
- ESP32-S3 DevKitC-1.

[Example DC/DC converter – AliExpress](https://nl.aliexpress.com/item/1005008257960729.html)

### Important precautions

- Disconnect mains power before modifying the PCB.
- Verify the converter input voltage rating.
- Verify the 5V output voltage before connecting the ESP32-S3.
- Ensure a common ground between the ESP32-S3 and the original PCB.
- Insulate the converter to prevent accidental short circuits.
- Do not power the ESP32-S3 simultaneously through USB and the external 5V supply unless appropriate power isolation is provided.

## General wiring diagram

```mermaid
flowchart TD
    PSU["Original IKEA power supply"]
    DCDC["DC/DC converter<br/>18V to 5V"]
    ESP["ESP32-S3 DevKitC-1<br/>N16R8"]
    AMP["Original AD82178 amplifier"]
    RTC["DS3231 RTC"]
    SPK["Original speaker"]
    ENC["Original rotary encoder"]
    BTN["Original buttons"]
    LED["Original LEDs"]

    PSU -->|18V| DCDC
    PSU --> AMP
    DCDC -->|5V| ESP

    ESP -->|I2S GPIO4, 5, 6| AMP
    ESP <-->|I2C GPIO7, 8| AMP
    ESP -->|Enable GPIO9| AMP

    AMP --> SPK

    ESP -->|3.3V and GND| RTC
    ESP <-->|I2C GPIO18, 21| RTC

    ENC -->|GPIO10, 11, 12| ESP
    BTN -->|GPIO13, 14| ESP
    ESP -->|PWM GPIO15, 16| LED
```

All modules share a common ground.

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
| External pull-ups | Original IKEA PCB resistors |
| Power enable | Active HIGH |

The original I²C pull-up resistors on the IKEA PCB
are retained.

No additional pull-up resistors are required
in the tested hardware configuration.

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

| LED | ESP32-S3 | Series resistor | PCB connection |
| :--- | :---: | :---: | :--- |
| White | GPIO15 | 1 kΩ | R11 right pad |
| Red | GPIO16 | 1 kΩ | R10 right pad |

- PWM frequency: 5 kHz
- Original SMD resistors R10 and R11 are removed.
- Two new 1 kΩ series resistors are installed.

Each GPIO is connected to the corresponding LED
solder pad through a new 1 kΩ resistor.

These resistors limit the LED current and protect
the ESP32-S3 GPIO outputs.

## DS3231 real-time clock

### Wiring

| DS3231 module | ESP32-S3 |
| :--- | :---: |
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO18 |
| SCL | GPIO21 |

### I²C configuration

| Parameter | Value |
| :--- | :--- |
| I²C controller | I2C_NUM_1 |
| Device address | 0x68 (7-bit) |
| Bus frequency | 100 kHz |
| Internal pull-ups | Disabled |
| Additional pull-ups | None |

The DS3231 module is powered directly from the
ESP32-S3 3.3V supply.

No additional external pull-up resistors are installed
in the tested configuration.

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

The following table provides the wiring mapping
between the ESP32-S3 and the original IKEA PCB.

| ESP32-S3 | Signal | Original PCB |
| :---: | :--- | :--- |
| GPIO4 | I²S LRCLK | R29 |
| GPIO5 | I²S BCLK | R36 |
| GPIO6 | I²S DATA OUT | R37 |
| GPIO7 | I²C SCL | TP SCL |
| GPIO8 | I²C SDA | TP SDA |
| GPIO9 | Amplifier enable | R33 |
| GPIO10 | Rotary encoder A | R35 |
| GPIO11 | Rotary encoder B | R9 |
| GPIO12 | Rotary encoder switch | R38 |
| GPIO13 | Front button | R52 |
| GPIO14 | Rear Bluetooth button | R7 |
| GPIO15 | White LED (via 1 kΩ resistor) | R11 |
| GPIO16 | Red LED (via 1 kΩ resistor) | R10 |
| GND | Common ground | TP GND |

### Annotated PCB

<img src="../images/# 🔌 Wiring and GPIO Pinout

> Hardware configuration based on firmware V0.15.4.

## ESP32-S3

- Board: ESP32-S3-DevKitC-1-N16R8
- Flash: 16 MB
- PSRAM: 8 MB (Octal, 80 MHz)
- Framework: ESP-IDF

## Power supply

The ESP32-S3 is powered from the original IKEA speaker power supply using a DC/DC step-down converter.

The input voltage is taken directly from the 18V test point on the original PCB.

### DC/DC converter connections

| Original PCB | DC/DC converter |
| :--- | :--- |
| TP 18V | IN+ |
| TP GND | IN- |

| DC/DC converter | ESP32-S3 |
| :--- | :--- |
| OUT+ (5V) | 5V |
| OUT- | GND |

### Components

- Original IKEA power supply (approximately 18V DC).
- DC/DC step-down converter (18V to 5V).
- ESP32-S3 DevKitC-1.

[Example DC/DC converter – AliExpress](https://nl.aliexpress.com/item/1005008257960729.html)

### Important precautions

- Disconnect mains power before modifying the PCB.
- Verify the converter input voltage rating.
- Verify the 5V output voltage before connecting the ESP32-S3.
- Ensure a common ground between the ESP32-S3 and the original PCB.
- Insulate the converter to prevent accidental short circuits.
- Do not power the ESP32-S3 simultaneously through USB and the external 5V supply unless appropriate power isolation is provided.

## General wiring diagram

```mermaid
flowchart TD
    PSU["Original IKEA power supply"]
    DCDC["DC/DC converter<br/>18V to 5V"]
    ESP["ESP32-S3 DevKitC-1<br/>N16R8"]
    AMP["Original AD82178 amplifier"]
    RTC["DS3231 RTC"]
    SPK["Original speaker"]
    ENC["Original rotary encoder"]
    BTN["Original buttons"]
    LED["Original LEDs"]

    PSU -->|18V| DCDC
    PSU --> AMP
    DCDC -->|5V| ESP

    ESP -->|I2S GPIO4, 5, 6| AMP
    ESP <-->|I2C GPIO7, 8| AMP
    ESP -->|Enable GPIO9| AMP

    AMP --> SPK

    ESP -->|3.3V and GND| RTC
    ESP <-->|I2C GPIO18, 21| RTC

    ENC -->|GPIO10, 11, 12| ESP
    BTN -->|GPIO13, 14| ESP
    ESP -->|PWM GPIO15, 16| LED
```

All modules share a common ground.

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
| External pull-ups | Original IKEA PCB resistors |
| Power enable | Active HIGH |

The original I²C pull-up resistors on the IKEA PCB
are retained.

No additional pull-up resistors are required
in the tested hardware configuration.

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

### Wiring

| DS3231 module | ESP32-S3 |
| :--- | :---: |
| VCC | 3.3V |
| GND | GND |
| SDA | GPIO18 |
| SCL | GPIO21 |

### I²C configuration

| Parameter | Value |
| :--- | :--- |
| I²C controller | I2C_NUM_1 |
| Device address | 0x68 (7-bit) |
| Bus frequency | 100 kHz |
| Internal pull-ups | Disabled |
| Additional pull-ups | None |

The DS3231 module is powered directly from the
ESP32-S3 3.3V supply.

No additional external pull-up resistors are installed
in the tested configuration.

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

The following table provides the wiring mapping
between the ESP32-S3 and the original IKEA PCB.

| ESP32-S3 | Signal | Original PCB |
| :---: | :--- | :--- |
| GPIO4 | I²S LRCLK | R29 |
| GPIO5 | I²S BCLK | R36 |
| GPIO6 | I²S DATA OUT | R37 |
| GPIO7 | I²C SCL | TP SCL |
| GPIO8 | I²C SDA | TP SDA |
| GPIO9 | Amplifier enable | R33 |
| GPIO10 | Rotary encoder A | R35 |
| GPIO11 | Rotary encoder B | R9 |
| GPIO12 | Rotary encoder switch | R38 |
| GPIO13 | Front button | R52 |
| GPIO14 | Rear Bluetooth button | R7 |
| GPIO15 | White LED | R11 |
| GPIO16 | Red LED | R10 |
| GND | Common ground | TP GND |

### Annotated PCB

<img src="../images/original-pcb-rear-annotated.webp" width="1000">

The PCB component references indicate the solder pads
to be used after removing the corresponding SMD
components.

For detailed component removal instructions and solder
pad identification, refer to the
[Original PCB and reverse engineering guide](original-pcb.md).

## Related documentation

- [Hardware overview](README.md)
- [Original PCB and reverse engineering](original-pcb.md)
- [Project overview](../README.md)
" width="1000">

The PCB component references indicate the solder pads
to be used after removing the corresponding SMD
components.

For detailed component removal instructions and solder
pad identification, refer to the
[Original PCB and reverse engineering guide](original-pcb.md).

## Related documentation

- [Hardware overview](README.md)
- [Original PCB and reverse engineering](original-pcb.md)
- [Project overview](../README.md)
