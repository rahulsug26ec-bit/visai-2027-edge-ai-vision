<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e1b4b,50:4c1d95,100:0891b2&height=200&section=header&text=NEXVISION&fontSize=52&fontColor=ffffff&desc=Ultra-Low-Cost%20Edge%20AI%20Vision%20on%20ESP32-S3&descAlignY=70&descSize=18&animation=fadeIn" width="100%" />

<img src="https://img.shields.io/badge/Status-In%20Progress-f59e0b?style=for-the-badge" />
<img src="https://img.shields.io/badge/VISAI-2027-7c3aed?style=for-the-badge" />
<img src="https://img.shields.io/badge/Ashok%20Leyland-PS%2001-0891b2?style=for-the-badge" />
<br/>
<img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/TinyML-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
<img src="https://img.shields.io/badge/C%2FC++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
<img src="https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white" />

**Real-time pass / defect inspection, fully on a ~₹1,000 microcontroller. No PC, no GPU, no cloud.**

</div>

---

## 🎯 Problem
Industrial machine-vision stations need costly computers and smart cameras, so they can't cover every checkpoint on a production line.
**Ashok Leyland PS 01** asks for an ultra-low-cost edge AI vision system on the ESP32-S3 with:

| Requirement | Target |
|---|---|
| Inference | 100% on-chip |
| Accuracy | > 95% |
| Response | Sub-second |
| Output | On-device display + Wi-Fi relay to a central processor |

## 💡 Our idea
A camera-based **first-line quality gate** that classifies each part as **PASS** or **DEFECT** in real time:
- 🟢 Green LED = pass  
- 🔴 Red LED + buzzer = alert  
- 📟 Verdict on a 0.96" OLED  
- 📡 Result sent over Wi-Fi (MQTT) to a central Raspberry Pi dashboard

It complements, not replaces, certified inspectors.

## 🧠 How it works
```mermaid
flowchart LR
    A[📷 OV2640 camera] --> B[ESP32-S3<br/>pre-process]
    B --> C[int8 CNN<br/>TFLite Micro / ESP-DL]
    C -->|PASS| D[🟢 Green LED]
    C -->|DEFECT| E[🔴 Red LED + buzzer]
    C --> F[📟 OLED verdict]
    C -->|MQTT over Wi-Fi| G[🖥️ Raspberry Pi<br/>central dashboard]
```

## 🔩 Hardware (prototype, approx. Dec 2026 prices)
| Part | Approx. cost |
|---|---|
| ESP32-S3 N16R8 CAM board + OV2640 | ₹1,050 – ₹1,150 |
| LED ring light | ₹200 |
| 0.96" OLED (I2C) | ₹250 |
| Green/Red LEDs, buzzer, resistors, wiring | ₹100 |
| 5 V adapter + regulator | ₹150 |
| Fixture / enclosure | ₹300 |
| **Total per unit** | **≈ ₹2,050 – ₹2,150** |

## 🗺️ Roadmap
- [x] Problem study and idea submitted to VISAI 2027
- [ ] Set up ESP32-S3 toolchain and camera test
- [ ] Collect and label dataset (pass / defect)
- [ ] Train and int8-quantise the model
- [ ] Deploy on-chip and measure accuracy + latency
- [ ] LEDs, buzzer, OLED and MQTT relay
- [ ] Build inspection fixture with lighting
- [ ] Validation results, demo video, final presentation (24 Feb 2027)

## 📊 Results
*To be added after prototype testing.*

## 👥 Team NEXVISION
**Francis Xavier Engineering College, Tirunelveli · B.E. ECE**
- **Rahul Jayanth Kumar S** (Team Lead) · [LinkedIn](https://www.linkedin.com/in/rahuljayanthkumar/) · [GitHub](https://github.com/rahulsug26ec-bit)
- **Muthumathi M**
- **Manju Sri Valli M**

## 📚 References
- Espressif Systems, ESP32-S3 Technical Reference Manual and ESP-DL documentation
- TensorFlow Lite for Microcontrollers documentation
- Edge Impulse documentation: training and deploying image classifiers to microcontrollers

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0891b2,50:4c1d95,100:1e1b4b&height=100&section=footer" width="100%" />
