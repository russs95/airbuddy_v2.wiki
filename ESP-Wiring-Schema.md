<img width="1000" alt="image" src="https://github.com/user-attachments/assets/7427fde3-26a3-4e86-bca1-ef892446600d" />

### AirBuddy Wiring Map (ESP32 DevKit – ESP-WROOM-32)

Here’s how we are wiring AirBuddy on the ESP32 board using female/female jumper cables.  
We strongly recommend following this color schema to stay consistent across builds.

---

| Left Side (Pins 15–1)                                      | Right Side (Pins 15–1)                                      |
|------------------------------------------------------------|-------------------------------------------------------------|
| 🟩 **15** ENABLE                                           | 🟦 **15** GPIO23 (MOSI) – Unused                           |
| ⬜ **14** GPIO36 (VP)                                      | 🟨 **14** GPIO22 → I²C SCL (OLED, ENS160, RTC)             |
| ⬜ **13** GPIO39 (VN)                                      | ⬜ **13** GPIO1 (TX0)                                       |
| ⬜ **12** GPIO34                                           | ⬜ **12** GPIO3 (RX0)                                       |
| ⬜ **11** GPIO35                                           | 🟩 **11** GPIO21 → I²C SDA (OLED, ENS160, RTC)             |
| ⬜ **10** GPIO32                                           | ⬜ **10** GPIO19                                            |
| ⬜ **9** GPIO33                                            | 🟧 **9** GPIO18    → LED LIGHT PIN                                          |
| ⬜ **8** GPIO25                                            | ⬜ **8** GPIO5                                              |
| ⬜ **7** GPIO26                                            | 🟠 **7** GPIO17 → GPS TX                                   |
| ⬜ **6** GPIO27                                            | 🔵 **6** GPIO16 → GPS RX                                   |
| ⬜ **5** GPIO14                                            | ⬜ **5** GPIO4                                              |
| ⬜ **4** GPIO12                                            | 🟪 **4** GPIO2  → BUTTON                                              |
| ⬜ **3** GPIO13                                            | ⬜ **3** GPIO15                                   |
| ⬛ **2** GND                                               | ⬛ **2** GND                                                |
| 🔴 **1** VIN (5V input if needed)                         | 🟥 **1** 3.3V → OLED VCC, ENS160 VCC, RTC VCC, GPS        |

---

**Orientation:**  
USB connector at the bottom.  
Pin numbering follows the graphic you provided (top to bottom on each side).

---

## 🔌 Active Connections

### I²C Bus (Shared)

- 🟩 **GPIO21 → SDA**
- 🟨 **GPIO22 → SCL**
- Used by:
  - OLED
  - ENS160
  - AHT21 (if present)
  - DS3231 RTC

### GPS (UART2)

- 🟠 **GPIO17 → GPS TX**
- 🔵 **GPIO16 → GPS RX**
- UART ID: 2
- Baud: 9600

### Push Button

- 🟪 **GPIO15 → Button signal**
- Other side → GND
- Uses internal pull-up

### Power

- 🟥 **3.3V → All 3.3V peripherals**
- ⬛ **All GNDs common**
- 🔴 **VIN** only if powering board externally

---

## 🎨 Color Legend

| Symbol | Color | Meaning |
|--------|-------|--------|
| 🟥 | Red | 3.3V Power |
| 🔴 | Red | 5V / VIN |
| ⬛ | Black | Ground (GND) |
| 🟩 | Green | I²C SDA |
| 🟨 | Yellow | I²C SCL |
| 🔵 | Blue | UART RX |
| 🟠 | Orange | UART TX |
| 🟪 | Purple | Button |
| ⬜ | — | Unused / Available GPIO |

---

## ⚠️ ESP32 Important Notes

- ❌ **Do NOT use GPIO 6–11** (connected to internal flash)
- ⚡ Always power sensors from **3.3V**, not 5V
- I²C default speed: **400kHz**
- Most SSD1306 OLEDs are **0x3C**, some are **0x3D**

---

This matches your `board_esp32.py` HAL:

```python
I2C_SDA = 21
I2C_SCL = 22

GPS_TX_PIN = 17
GPS_RX_PIN = 16
