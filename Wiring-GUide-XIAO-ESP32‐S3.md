![XIAO ESP32-S3 Pinout](https://community-assets.home-assistant.io/original/4X/a/3/4/a3453904312c918df3d68d7e4addb164fd72de5c.jpeg)

## AirBuddy Wiring Map — Seeed Studio XIAO ESP32-S3

This wiring guide is for the **Seeed Studio XIAO ESP32-S3** AirBuddy build.

The XIAO ESP32-S3 is much smaller than the full-size ESP32-S3 development board, so it exposes fewer pins. For AirBuddy, we use one shared I2C bus for the OLED, RTC, SCD41, AHT sensor, and INA219, plus one UART connection for the GPS module.

We highly recommend following the wire colors below. Future AirBuddy builds and documentation will follow this same color schema.

---

## Recommended Wire Colors

| Color | Purpose |
|---|---|
| 🟥 Red | 3.3V power |
| ⚫ Black | Ground |
| 🟩 Green | I2C SDA |
| 🟨 Yellow | I2C SCL |
| 🔵 Blue | GPS UART RX/TX line |
| 🟠 Orange | GPS UART RX/TX line |
| 🟪 Purple | Button signal |
| ⬜ White | Unused / optional GPIO |

---

## XIAO ESP32-S3 Pin Use

| XIAO Pin | ESP32-S3 GPIO | AirBuddy Use | Wire Color |
|---|---:|---|---|
| **3V3** | — | OLED VCC, RTC VCC, SCD41 VCC, AHT10/AHT21 VCC, INA219 VCC | 🟥 Red |
| **GND** | — | Shared ground for all modules | ⚫ Black |
| **5V** | — | USB 5V / optional external 5V input; usually not used for sensors | ⬜ White |
| **D0** | GPIO1 | Spare / optional future analog input | ⬜ White |
| **D1** | GPIO2 | Spare / optional future analog input | ⬜ White |
| **D2** | GPIO3 | Spare / optional sensor interrupt | ⬜ White |
| **D3** | GPIO4 | AirBuddy button signal | 🟪 Purple |
| **D4** | GPIO5 | I2C SDA → OLED, RTC, SCD41, AHT10/AHT21, INA219 | 🟩 Green |
| **D5** | GPIO6 | I2C SCL → OLED, RTC, SCD41, AHT10/AHT21, INA219 | 🟨 Yellow |
| **D6** | GPIO43 | UART TX → GPS RX | 🔵 Blue |
| **D7** | GPIO44 | UART RX ← GPS TX | 🟠 Orange |
| **D8** | GPIO7 | Spare / optional SPI SCK | ⬜ White |
| **D9** | GPIO8 | Spare / optional SPI MISO | ⬜ White |
| **D10** | GPIO9 | Spare / optional SPI MOSI | ⬜ White |

---

## I2C Sensor Bus

All I2C modules share the same four lines:

| Module Pin | Connects To XIAO ESP32-S3 |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA | D4 / GPIO5 |
| SCL | D5 / GPIO6 |

AirBuddy currently uses this shared I2C bus for:

- OLED display
- RTC module
- SCD41 CO₂ sensor
- AHT10 or AHT21 temperature/humidity sensor
- INA219 voltage/current monitor

### Important I2C Address Notes

Typical addresses:

| Module | Typical I2C Address |
|---|---:|
| OLED SSD1306 | `0x3C` |
| SCD41 | `0x62` |
| DS3231 RTC | `0x68` |
| AHT10 / AHT21 | `0x38` |
| INA219 | commonly `0x40` or configurable |

Do **not** place both an AHT10 and AHT21 on the same I2C bus unless one of them has a different address or you are using an I2C multiplexer. They usually share the same `0x38` address.

---

## GPS UART Wiring

The GPS module uses UART.

| GPS Module Pin | Connects To XIAO ESP32-S3 |
|---|---|
| GPS VCC | 3V3 or 5V, depending on your GPS module |
| GPS GND | GND |
| GPS TX | D7 / GPIO44 / XIAO RX |
| GPS RX | D6 / GPIO43 / XIAO TX |

Remember: UART lines cross.

- XIAO TX goes to GPS RX
- XIAO RX goes to GPS TX

If your GPS module only sends data and does not need configuration commands, you may only need:

- GPS TX → XIAO RX / GPIO44
- GPS GND → XIAO GND
- GPS VCC → suitable power

---

## Button Wiring

| Button Pin | Connects To |
|---|---|
| One side of button | D3 / GPIO4 |
| Other side of button | GND |

Firmware should configure the button pin with an internal pull-up:

```python
Pin(4, Pin.IN, Pin.PULL_UP)