Here's a breakdown of the hardware components required for the airBuddy 2.1 project...



| Component                                             | Description                                                                                                                                  |
| ----------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| 🧠 **Raspberry Pi Pico 2 W**                          | Core microcontroller with Wi-Fi. Make sure you buy the version with **pre-soldered pin headers**.                                            |
| 🔌 **Micro USB cable(s)**                             | Used to power the Pico and upload MicroPython / airBuddy firmware during development.                                                        |
| 🌫 **ENS160 + AHT21 Sensor Board**                    | Primary air sensor measuring **eCO₂, TVOC, temperature, and humidity**. Choose a version with **preinstalled pin headers**.                  |
| 🖥 **0.96" SSD1306 OLED (I²C)**                       | 128×64 pixel display for UI and readings. (Optional second OLED later if desired.)                                                           |
| 🔘 **Momentary Push Button**                          | Solid metal momentary button used to trigger readings, wake screens, or cycle views.                                                         |
| 🔌 **Jumper Wires**                                   | Female-to-female jumper wires (color assortment recommended).                                                                                |
| 🔋 **5V Power Source**                                | USB power bank, wall adapter, or battery shield (Li-ion / 18650 / solar later).                                                              |
| 🧭 **NEO-6M GPS Module**                              | Provides **latitude, longitude, altitude, and UTC time** for geotagged air readings. UART-based.                                             |
| 🧩 **TCA9548A I²C Multiplexer**                       | Expands the Pico’s I²C bus to **8 independent channels**, allowing multiple OLEDs, sensors, and future expansions without address conflicts. |
| ⏰ **DS3231 RTC Module**                               | High-accuracy real-time clock with coin-cell backup. Keeps time when the device is powered off.                                              |
| 🌬 **(Optional) Particle Sensor (PMS7003 / PMS5003)** | Measures **PM1.0 / PM2.5 / PM10** particulate matter via UART. Adds real air pollution insight.                                              |
| 🧪 **(Optional) True CO₂ Sensor (SCD30 / SCD41)**     | NDIR-based **true CO₂ ppm** measurement. More accurate than eCO₂ estimates from VOC sensors.                                                 |
