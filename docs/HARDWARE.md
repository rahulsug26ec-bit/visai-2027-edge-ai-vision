# 🔩 Hardware

> Status: **parts list and pin plan**. Wiring diagram and prototype photos will be added after the build.

## Bill of materials (approx. Dec 2026 prices)
| # | Part | Qty | Approx. cost |
|:-:|:--|:-:|--:|
| 1 | ESP32-S3 N16R8 CAM board + OV2640 | 1 | ₹1,050 – ₹1,150 |
| 2 | 0.96" OLED SSD1306 (I2C) | 1 | ₹250 |
| 3 | LED ring light | 1 | ₹200 |
| 4 | Green + red LED, buzzer, resistors, wires | 1 set | ₹100 |
| 5 | 5 V adapter + regulator | 1 | ₹150 |
| 6 | Fixture / enclosure | 1 | ₹300 |
| | **Total** | | **≈ ₹2,050 – ₹2,150** |

## Pin plan (draft, to verify against the exact board)
| Function | ESP32-S3 pin | Note |
|:--|:--|:--|
| OLED SDA | GPIO 1 | I2C |
| OLED SCL | GPIO 2 | I2C |
| Green LED | GPIO 14 | via 220 Ω |
| Red LED | GPIO 21 | via 220 Ω |
| Buzzer | GPIO 47 | active buzzer |
| Camera | on-board | board's default camera pins |

## To add
- [ ] Circuit diagram (KiCad)
- [ ] Prototype photos
- [ ] Fixture dimensions
