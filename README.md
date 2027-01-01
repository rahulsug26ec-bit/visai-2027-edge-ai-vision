<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f0c29,50:302b63,100:0E7490&height=260&section=header&text=NEXVISION&fontSize=72&fontColor=ffffff&fontAlignY=38&desc=Edge%20AI%20Vision%20%E2%80%A2%20ESP32-S3%20%E2%80%A2%20VISAI%202027&descAlignY=62&descSize=20&animation=twinkling" width="100%" />

<a href="#"><img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=22&duration=3000&pause=800&color=00D4FF&center=true&vCenter=true&width=720&lines=See.+Think.+Decide.+On+a+%E2%82%B91%2C000+chip.;Real-time+PASS+%2F+DEFECT+inspection;On-device+AI+%E2%80%94+no+cloud+inference.;Built+for+Ashok+Leyland+PS+01" alt="typing" /></a>

<img src="https://img.shields.io/badge/Status-Design%20Stage-f59e0b?style=for-the-badge&labelColor=0f0c29" />
<img src="https://img.shields.io/badge/VISAI-2027-7c3aed?style=for-the-badge" />
<img src="https://img.shields.io/badge/Ashok%20Leyland-PS%2001-0891b2?style=for-the-badge" />
<br/>
<img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/TinyML-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
<img src="https://img.shields.io/badge/C%2FC++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
<img src="https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white" />

**Real-time pass / defect inspection on a ~₹1,000 microcontroller.** AI inference runs locally on the ESP32-S3, without requiring a PC, GPU or cloud-based inference. An optional Raspberry Pi dashboard receives monitoring data.

</div>

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 🎯 Problem
Industrial machine-vision stations need costly computers and smart cameras, so they can't cover every checkpoint on a production line.
**Ashok Leyland PS 01** asks for an ultra-low-cost edge AI vision system on the ESP32-S3 with:

| Requirement | Target |
|---|---|
| Inference | 100% on-chip |
| Accuracy | > 95% (target) |
| Response | Sub-second (target) |
| Output | On-device display + Wi-Fi relay to a central processor |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 💡 Our idea
A camera-based **first-line quality gate** that classifies each part as **PASS** or **DEFECT** in real time:
- 🟢 Green LED = pass  
- 🔴 Red LED + buzzer = alert  
- 📟 Verdict on a 0.96" OLED  
- 📡 Result sent over Wi-Fi (MQTT) to an optional Raspberry Pi monitoring dashboard

It complements, not replaces, certified inspectors.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 🧠 How it works
```mermaid
%%{init: {"theme":"dark","themeVariables":{"primaryColor":"#302b63","primaryTextColor":"#ffffff","primaryBorderColor":"#00d4ff","lineColor":"#00d4ff"}}}%%
flowchart LR
    A[📷 OV2640 camera] --> B[ESP32-S3<br/>pre-process]
    B --> C[int8 CNN<br/>TFLite Micro / ESP-DL]
    C -->|PASS| D[🟢 Green LED]
    C -->|DEFECT| E[🔴 Red LED + buzzer]
    C --> F[📟 OLED verdict]
    C -->|MQTT over Wi-Fi| G[🖥️ Raspberry Pi<br/>optional monitoring dashboard]
```

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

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

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 🗺️ Roadmap
- [x] Problem study and idea submitted to VISAI 2027
- [ ] Set up ESP32-S3 toolchain and camera test
- [ ] Collect and label dataset (pass / defect)
- [ ] Train and int8-quantise the model
- [ ] Deploy on-chip and measure accuracy + latency
- [ ] LEDs, buzzer, OLED and MQTT relay
- [ ] Build inspection fixture with lighting
- [ ] Validation results, demo video, final presentation (24 Feb 2027)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## ✅ Status
| Stage | Status |
|:--|:--|
| Problem study & idea submitted | ✅ Done |
| Parts & toolchain | ⏳ Planned (parts list ready, not ordered yet) |
| Firmware (camera, outputs, MQTT) | ⏳ Planned (proposed design only) |
| Dataset & model | ⏳ Planned |
| Measured accuracy / latency / memory | ⏳ Published only after real tests |
| Demo video | ⏳ Planned |

## 📚 Docs
- [Architecture](docs/ARCHITECTURE.md)
- [Hardware & pin plan](docs/HARDWARE.md)
- [Dataset & model plan](docs/DATASET_AND_MODEL.md)

## 🛠️ Setup (planned toolchain)
1. Install Arduino IDE 2 and add the **esp32 by Espressif** board package
2. Select *ESP32S3 Dev Module*, enable **PSRAM: OPI**
3. Flash `firmware/` (coming soon)

## ⚠️ Limitations (known up front)
- One defect type per trained model; new parts need new data
- Sensitive to lighting changes, so a fixed light fixture is part of the design
- A first-line screening gate, not a replacement for certified inspection

## 📊 Results
*Measured results will appear here after prototype testing. No estimated numbers are shown as results.*

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 👥 Team NEXVISION
**Francis Xavier Engineering College, Tirunelveli · B.E. ECE**
- **Rahul Jayanth Kumar S** (Team Lead) · [LinkedIn](https://www.linkedin.com/in/rahuljayanthkumar/) · [GitHub](https://github.com/rahulsug26ec-bit)
- **Muthumathi M**
- **Manju Sri Valli M**

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 📚 References
- Espressif Systems, ESP32-S3 Technical Reference Manual and ESP-DL documentation
- TensorFlow Lite for Microcontrollers documentation
- Edge Impulse documentation: training and deploying image classifiers to microcontrollers

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&size=16&duration=4000&pause=1000&color=A78BFA&center=true&vCenter=true&width=500&lines=Build+%3E+Sign+up" />

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00d4ff,50:302b63,100:0f0c29&height=130&section=footer" width="100%" />
