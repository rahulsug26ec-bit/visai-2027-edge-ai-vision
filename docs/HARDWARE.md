# 🔩 Hardware (proposed)

> Status: **DESIGN STAGE**. Hardware shortlist prepared; final selection and purchasing pending. No wiring or prototype exists yet.

## Hardware shortlist (proposed; final selection pending)
| # | Component | Purpose |
|:-:|:--|:--|
| 1 | ESP32-S3 development board (camera-capable, with PSRAM) | Image processing and AI inference |
| 2 | OV2640 camera | Component image capture |
| 3 | Green LED | PASS indication |
| 4 | Red LED | ALERT indication |
| 5 | Buzzer | Audible ALERT |
| 6 | Regulated power supply | Stable 5 V / 3.3 V |
| 7 | Optional display, resistors, wiring, lighting, fixture | Supporting components where applicable |

## Indicative cost
The submitted VISAI 2027 presentation estimates **≈ ₹1,815 – ₹3,020 per complete inspection unit**. This is the whole unit, not the ESP32-S3 board alone. Actual cost depends on board variant, camera compatibility and supplier.

## Pin plan (draft, to verify against the exact board)
| Function | ESP32-S3 pin | Note |
|:--|:--|:--|
| Green LED | GPIO 14 | via 220 Ω |
| Red LED | GPIO 21 | via 220 Ω |
| Buzzer | GPIO 47 | active buzzer |
| Optional display SDA / SCL | GPIO 1 / GPIO 2 | I2C |
| Camera | on-board | board's default camera pins |

## To add after implementation
- [ ] Circuit diagram (KiCad)
- [ ] Prototype photos
- [ ] Fixture dimensions
