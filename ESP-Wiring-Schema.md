<img width="1366" height="780" alt="image" src="https://github.com/user-attachments/assets/7427fde3-26a3-4e86-bca1-ef892446600d" />

# AirBuddy ESP32 Wiring Map

**Board:** ESP32 DevKit (30‑pin typical layout)\
**Orientation:** USB Connector at TOP

------------------------------------------------------------------------

## 🔌 AirBuddy Wiring Map -- ESP32

  -----------------------------------------------------------------------
  Left Side (USB UP)                 Right Side (USB UP)
  ---------------------------------- ------------------------------------
  🟥 **3V3** → OLED VCC, ENS160 VCC, 🔴 **VIN (5V IN from Battery)**
  RTC VCC, GPS VCC                   

  ⬛ **GND** → OLED GND, ENS160 GND, ⚫ **GND (Battery GND)**
  RTC GND                            

  🟩 **GPIO21** → OLED SDA, ENS160   ⬜ GPIO19
  SDA, RTC SDA                       

  🟨 **GPIO22** → OLED SCL, ENS160   ⬜ GPIO18
  SCL, RTC SCL                       

  🟦 **GPIO16** ← GPS TX             ⬜ GPIO5

  🟧 **GPIO17** → GPS RX             ⬜ GPIO4

  🟪 **GPIO15** → BUTTON (internal   ⬜ GPIO2
  pull-up)                           

  ⬜ GPIO13                          ⬜ GPIO23

  ⬜ GPIO12                          ⬜ GPIO14

  ⬜ GPIO27                          ⬜ GPIO25

  ⬜ GPIO26                          ⬜ GPIO33

  ⬜ GPIO32                          ⬜ GPIO35 (input only)

  ⬜ GPIO34 (input only)             ⬜ GPIO39 (input only)
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 📌 Notes (ESP32-Specific)

### I²C Bus

-   SDA → **GPIO21**
-   SCL → **GPIO22**
-   All I²C devices share this bus
-   400kHz supported

------------------------------------------------------------------------

### GPS (UART2)

-   UART ID = 2
-   TX (ESP → GPS RX) → **GPIO17**
-   RX (ESP ← GPS TX) → **GPIO16**
-   Baud: **9600**

------------------------------------------------------------------------

### Button

-   GPIO15 with internal pull-up
-   Connect other leg to GND
-   If boot issues occur, move to GPIO27

------------------------------------------------------------------------

### Power

-   All sensors powered from **3V3**
-   VIN = 5V battery input
-   All grounds common

------------------------------------------------------------------------

## 🎨 Color Legend

  Symbol   Color    Meaning
  -------- -------- ----------------
  🟥       Red      3.3V Power
  🔴       Red      5V Power
  ⬛       Black    Ground
  🟩       Green    I²C SDA
  🟨       Yellow   I²C SCL
  🟦       Blue     GPS RX
  🟧       Orange   GPS TX
  🟪       Purple   Button
  ⬜       ---      Available GPIO

------------------------------------------------------------------------

## ⚠️ Important ESP32 Safety Notes

-   Do **NOT** use GPIO 6--11 (flash pins).
-   GPIO34--39 are input-only.
-   Avoid holding GPIO0 LOW during boot (enters flash mode).
-   If board repeatedly enters download mode, check BOOT button or GPIO0
    wiring.

