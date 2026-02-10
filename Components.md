Here's a breakdown of the hardware components required for the airBuddy 2.1 project...

<html><head></head><body>
Component | Description | Tier | Price (IDR) | 🛒
-- | -- | -- | -- | --
Raspberry Pi Pico 2 W | Core microcontroller with Wi-Fi. Buy with pre-soldered pin headers. | Core | ~125k | 🔗
Micro USB Cable | Power + firmware upload during development. | Core | ~15k | 🔗
ENS160 + AHT21 Sensor Board | Measures eCO₂, TVOC, temperature, and humidity (I²C). | Core | ~140k | 🔗
SSD1306 0.96" OLED (I²C) | 128×64 monochrome display for UI and readings. | Core | ~60k | 🔗
Momentary Push Button (Metal) | User input: trigger reading, wake screen, cycle views. | Core | ~30k | 🔗
Jumper Wires (Female–Female) | Wiring between Pico, sensors, and display. | Core | ~20k | 🔗
5V Power Source | USB power bank, wall adapter, or battery shield. | Core | ~70k | 🔗
NEO-6M GPS Module | Location + UTC time for geotagged air data (UART). | Nice | ~110k | 🔗
DS3231 RTC Module | High-accuracy real-time clock with coin-cell backup. | Nice | ~35k | 🔗
TCA9548A I²C Multiplexer | Expands I²C to 8 channels, avoids address conflicts. | Nice | ~60k | 🔗
PMS5003 / PMS7003 Particle Sensor | Measures PM1.0 / PM2.5 / PM10 via UART. | Pro | ~350k | 🔗
SCD30 / SCD41 CO₂ Sensor | True NDIR CO₂ ppm measurement (high accuracy). | Pro | ~950k | 🔗

</body></html>

