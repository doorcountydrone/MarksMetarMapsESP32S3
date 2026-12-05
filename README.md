# Marks MetarMap — XIAO ESP32S3

OTA firmware channel for Seeed Studio XIAO ESP32S3 (PSRAM MicroPython).

| Channel | Repo | Purpose |
|---------|------|---------|
| **This repo** | [MarksMetarMapsESP32S3](https://github.com/doorcountydrone/MarksMetarMapsESP32S3) | S3 board firmware OTA (`version.json` + `.py` files) |
| Pico W / 2W | [MarksMetarMaps](https://github.com/doorcountydrone/MarksMetarMaps) | Pico firmware OTA |
| Android app | [MarksMetarMapApp](https://github.com/doorcountydrone/MarksMetarMapApp) | APK releases (unchanged) |

Flash source of truth in the project tree: `MarksMetarMap/pico_s3` (same files as this repo root).

Device OTA reads `version.json` from raw GitHub first, then GitHub Pages as fallback.

## Version

Current: **1.1.62**

Includes dual Wi‑Fi fallback, past/future forecast toggle, auto timezone/DST, and AP bring-up fix for ESP32-S3. Map LED identify (POST /identify).

## Wiring

See `WIRING.txt`.
