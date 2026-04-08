![alt](https://community-assets.home-assistant.io/original/4X/a/3/4/a3453904312c918df3d68d7e4addb164fd72de5c.jpeg)

### AirBuddy Wiring Map
Here's how we are using the pins thus far with female/female jumper cables on the ESP32-S3. We highly recommend following our selection of colors for your wires. We'll be sticking to this wire color schema in future versions.

| Left Side (Top → Bottom)                                          | Right Side (Top → Bottom)                         |
|-------------------------------------------------------------------|---------------------------------------------------|
| 🟥 **1** 3V3 → OLED VCC, RTC VCC, SCD41 VCC, AHT10 VCC, INA219 VCC | ⚫ **1** GND                                       |
| 🟥 **2** 3V3 → optional extra 3.3V rail                           | 🔵 **2** GPIO43 → GPS RX                          |
| ⬜ **3** RST                                                      | 🟠 **3** GPIO44 → GPS TX                          |
| 🟪 **4** GPIO4 → BUTTON                                           | ⬜ **4** GPIO1                                    |
| ⬜ **5** GPIO5                                                    | ⬜ **5** GPIO2                                    |
| ⬜ **6** GPIO6                                                    | ⬜ **6** GPIO42                                   |
| ⬜ **7** GPIO7                                                    | ⬜ **7** GPIO41                                   |
| 🟩 **8** GPIO8 → OLED SDA, RTC SDA, SCD41 SDA, AHT10 SDA, INA219 SDA | ⬜ **8** GPIO40                                   |
| 🟨 **9** GPIO9 → OLED SCL, RTC SCL, SCD41 SCL, AHT10 SCL, INA219 SCL | ⬜ **9** GPIO39                                   |
| ⬜ **10** GPIO10                                                  | ⬜ **10** GPIO38                                  |
| ⬜ **11** GPIO11                                                  | ⬜ **11** GPIO37                                  |
| ⬜ **12** GPIO12                                                  | ⬜ **12** GPIO36                                  |
| ⬜ **13** GPIO13                                                  | ⬜ **13** GPIO35                                  |
| ⬜ **14** GPIO14                                                  | ⬜ **14** GPIO0 (BOOT — avoid for wiring)         |
| ⚫ **15** GND                                                     | ⬜ **15** GPIO45 (avoid for wiring)               |
| ⬜ **16** GPIO43                                                  | 🟧 **16** GPIO48 → onboard RGB LED               |
| ⬜ **17** GPIO44                                                  | ⬜ **17** GPIO47                                  |
| ⬜ **18** GPIO1                                                   | ⬜ **18** GPIO21                                  |
| ⬜ **19** GPIO2                                                   | ⬜ **19** GPIO20 (USB D+)                         |
| 🟥 **20** 5V                                                     | ⬜ **20** GPIO19 (USB D-)                         |
| ⚫ **21** GND                                                     | ⚫ **21** GND                                     |