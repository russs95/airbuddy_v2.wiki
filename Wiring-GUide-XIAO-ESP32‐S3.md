![XIAO ESP32-S3 Pinout](https://p.kagi.com/proxy/image-154-1024x468.png?c=Vfl6XPJbDCiWZ5UKwg9Lo8BihlEKTSJ4r20X3vC41dhmkohmp8vmADbNdp-PeK2mosiJybrUhyZa4l0vDjbULW9Uo9nTQwwiOJKsJcSqQOpBPKAr6UXUIut_O9Hl33jl)

### AirBuddy Wiring Map — XIAO ESP32-S3

Here's how we are using the pins thus far with female/female jumper cables on the **Seeed Studio XIAO ESP32-S3**.

This chart matches the board orientation shown above: **USB-C port facing up**, component side visible.

We highly recommend following our selection of colors for your wires. We'll be sticking to this wire color schema in future versions.

| Left Side (Top → Bottom) | Right Side (Top → Bottom) |
|---|---|
| ⬜ **1** GPIO1 / A0 / D0 — spare | 🟥 **1** 5V — optional 5V input/output |
| ⬜ **2** GPIO2 / A1 / D1 — spare | ⚫ **2** GND → shared ground |
| ⬜ **3** GPIO3 / A2 / D2 — spare | 🟥 **3** 3V3 → OLED VCC, RTC VCC, SCD41 VCC, AHT10/AHT21 VCC, INA219 VCC |
| 🟪 **4** GPIO4 / A3 / D3 → BUTTON | ⬜ **4** GPIO9 / A10 / D10 / MOSI — spare |
| 🟩 **5** GPIO5 / A4 / D4 / SDA → OLED SDA, RTC SDA, SCD41 SDA, AHT10/AHT21 SDA, INA219 SDA | ⬜ **5** GPIO8 / A9 / D9 / MISO — spare |
| 🟨 **6** GPIO6 / A5 / D5 / SCL → OLED SCL, RTC SCL, SCD41 SCL, AHT10/AHT21 SCL, INA219 SCL | ⬜ **6** GPIO7 / A8 / D8 / SCK — spare |
| 🔵 **7** GPIO43 / D6 / TX → GPS RX | 🟠 **7** GPIO44 / D7 / RX ← GPS TX |

---

### Wire Color Schema

| Color | Purpose |
|---|---|
| 🟥 Red | Power |
| ⚫ Black | Ground |
| 🟩 Green | I2C SDA |
| 🟨 Yellow | I2C SCL |
| 🔵 Blue | UART TX from XIAO to GPS RX |
| 🟠 Orange | UART RX on XIAO from GPS TX |
| 🟪 Purple | Button signal |
| ⬜ White | Spare / unused GPIO |

---

### I2C Sensor Bus

All I2C modules share the same four wires:

| Sensor Pin | XIAO ESP32-S3 Pin |
|---|---|
| VCC | 3V3 |
| GND | GND |
| SDA | GPIO5 / D4 / SDA |
| SCL | GPIO6 / D5 / SCL |

Current AirBuddy I2C modules:

- OLED display
- RTC module
- SCD41 CO₂ sensor
- AHT10 or AHT21 temperature/humidity sensor
- INA219 voltage/current monitor

---

### GPS UART Wiring

UART wiring crosses between the XIAO and the GPS module:

| GPS Module Pin | XIAO ESP32-S3 Pin |
|---|---|
| GPS VCC | 3V3 or 5V, depending on GPS module |
| GPS GND | GND |
| GPS RX | GPIO43 / D6 / TX |
| GPS TX | GPIO44 / D7 / RX |

In plain terms:

- XIAO TX → GPS RX
- GPS TX → XIAO RX

---

### Button Wiring

| Button Pin | XIAO ESP32-S3 Pin |
|---|---|
| Button signal | GPIO4 / D3 |
| Button ground | GND |

Firmware should configure the button pin with an internal pull-up:

```python
Pin(4, Pin.IN, Pin.PULL_UP)


FLASHING THE XIAO:

pipx install esptool
esptool.py version
ERASE:
esptool.py --chip esp32s3 --port /dev/ttyACM0 erase-flash

Then flash MicroPython:
esptool.py --chip esp32s3 --port /dev/ttyACM0 --baud 460800 write-flash -z 0x0 ~/Downloads/ESP32_GENERIC_S3-20260406-v1.28.0.bin