<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0f0c29,50:302b63,100:0E7490&height=260&section=header&text=NEXVISION&fontSize=72&fontColor=ffffff&fontAlignY=38&desc=Ultra-Low-Cost%20Edge%20AI%20Vision%20Inspection%20%E2%80%A2%20VISAI%202027&descAlignY=62&descSize=20&animation=twinkling" width="100%" />

<a href="#"><img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=700&size=22&duration=3000&pause=800&color=00D4FF&center=true&vCenter=true&width=720&lines=Proposed+Edge+AI+vision+inspection;PASS+%2F+ALERT+first-line+screening;On-device+AI+on+ESP32-S3;Status%3A+Design+Stage" alt="typing" /></a>

<img src="https://img.shields.io/badge/Status-Design%20Stage-f59e0b?style=for-the-badge&labelColor=0f0c29" />
<img src="https://img.shields.io/badge/VISAI-2027-7c3aed?style=for-the-badge" />
<img src="https://img.shields.io/badge/Ashok%20Leyland-PS%2001-0891b2?style=for-the-badge" />
<br/>
<img src="https://img.shields.io/badge/ESP32--S3-E7352C?style=for-the-badge&logo=espressif&logoColor=white" />
<img src="https://img.shields.io/badge/TinyML-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
<img src="https://img.shields.io/badge/C%2FC++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" />
<img src="https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white" />

### NEXVISION – Ultra-Low-Cost Edge AI-Based Vision System for Real-Time Quality Inspection in Automobile Manufacturing Using ESP32-S3

**VISAI 2027 · Ashok Leyland PS 01 · Francis Xavier Engineering College, Tirunelveli**

</div>

> [!IMPORTANT]
> **Status: DESIGN STAGE.** This repository documents our *proposed* system. No firmware, dataset, trained model, prototype or test results exist yet. Accuracy and response figures are **targets**, not measurements. Costs are **indicative**.



<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 🧭 Project overview
NEXVISION is a proposed **first-line visual screening system** for automotive manufacturing checkpoints. A low-cost camera module captures each component, a lightweight AI model is proposed to run **entirely on the ESP32-S3**, and the system gives a **PASS / ALERT** indication, or asks for **manual verification** when the model is unsure. It is intended to **supplement existing quality inspection, not replace certified inspectors.**

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 🎯 Problem statement
Industrial machine-vision stations usually depend on costly computers and smart cameras, so they are not practical at every checkpoint on a production line. **Ashok Leyland PS 01** asks for an ultra-low-cost Edge AI vision system on the ESP32-S3.

| Proposed success criterion | Type |
|:--|:--|
| > 95% classification accuracy | 🎯 Target |
| Sub-second response | 🎯 Target |
| Fully on-chip AI inference | 🎯 Target (proposed design) |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 💡 Proposed solution
A fixed camera station that checks **component presence, incorrect orientation and defined visible defects**:
- 🟢 **Green LED** = PASS
- 🔴 **Red LED + buzzer** = ALERT
- 🟡 Low-confidence result = **manual verification** by the operator
- 📡 Results sent over **Wi-Fi** to an **optional Raspberry Pi** for central monitoring, logging and defect-trend analysis

| Role | Device |
|:--|:--|
| Image processing + AI inference (proposed) | **ESP32-S3** |
| Optional central monitoring, logging, defect-trend analysis | **Raspberry Pi** (not required for inference) |
| Communication of inspection results | **Wi-Fi** |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## ✨ Novelty and scope
- **Inference on a microcontroller-class board**, so no PC, GPU or cloud inference is required at the checkpoint.
- **Confidence-aware decision**: uncertain predictions go to manual verification instead of a forced verdict.
- **Low indicative cost per unit**, which could make screening possible at more checkpoints.
- **Scope:** one fixed station, controlled lighting and positioning, a small set of defined defect types per trained model. Not a replacement for certified inspection.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 🧠 Proposed architecture
```mermaid
%%{init: {"theme":"dark","themeVariables":{"primaryColor":"#302b63","primaryTextColor":"#ffffff","primaryBorderColor":"#00d4ff","lineColor":"#00d4ff"}}}%%
flowchart LR
    A["1 · CAPTURE<br/>OV2640 camera"] --> B["2 · PROCESS<br/>prepare image"]
    B --> C["3 · INFER<br/>lightweight model<br/>on ESP32-S3"]
    C --> D{"4 · DECIDE<br/>prediction + confidence"}
    D -->|PASS| E["🟢 Green LED"]
    D -->|ALERT| F["🔴 Red LED + buzzer"]
    D -->|low confidence| G["🟡 Manual verification"]
    D -. Wi-Fi .-> H["🖥️ Raspberry Pi (optional)<br/>monitoring · logging · trends"]
```
| Stage | What happens (proposed) |
|:--|:--|
| 1. CAPTURE | OV2640 camera captures the automotive component image |
| 2. PROCESS | Image is prepared for inference (crop, resize, normalise) |
| 3. INFER | Proposed lightweight quantised CNN runs locally on the ESP32-S3 |
| 4. DECIDE | Model prediction and confidence are evaluated against a threshold |
| 5. INDICATE | PASS / ALERT, or manual verification when confidence is low |

More detail: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 🔩 Hardware requirements (proposed)
- ESP32-S3 development board (camera-capable, with PSRAM)
- OV2640 camera
- Green LED and red LED
- Buzzer
- Regulated power supply
- Optional display and supporting components (resistors, wiring, fixture, lighting) where applicable

Pin plan and part notes: [docs/HARDWARE.md](docs/HARDWARE.md)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 🧪 Software and AI workflow (proposed)
```mermaid
flowchart LR
    A[Image collection<br/>+ labelling] --> B[Lightweight CNN<br/>training] --> C[Model<br/>validation] --> D[Optimisation +<br/>INT8 quantisation] --> E[ESP32-S3<br/>deployment] --> F[On-device<br/>inference testing]
```
Candidate tools: TensorFlow / Edge Impulse for training, TensorFlow Lite for Microcontrollers or ESP-DL for deployment. Details: [docs/DATASET_AND_MODEL.md](docs/DATASET_AND_MODEL.md)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 🗺️ Implementation roadmap
| Stage | Status |
|:--|:--|
| Problem study and abstract submitted to VISAI 2027 | ✅ Done |
| System architecture and hardware selection | 🔵 Current focus (design stage) |
| Parts and toolchain | ⏳ Planned (not ordered yet) |
| Image collection and labelling | ⏳ Planned |
| Model training, validation, INT8 quantisation | ⏳ Planned |
| ESP32-S3 deployment and firmware (camera, outputs, Wi-Fi) | ⏳ Planned |
| On-device testing and validation | ⏳ Planned |
| Demo video | ⏳ Planned |

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 📏 Testing and validation plan
Measurements will be recorded **only after implementation**. Nothing below is a result.

| Parameter | How it will be measured | Target | Measured |
|:--|:--|:--|:--|
| Classification accuracy | Held-out test images at the station | > 95% | — |
| Precision and recall | Per class (PASS / ALERT) on the test set | To be set | — |
| On-device inference time | Timer around inference on the ESP32-S3 | < 1 s | — |
| False-alert rate | Good parts wrongly flagged ALERT | To be set | — |
| Repeatability | Same parts re-tested under controlled lighting and positioning | To be set | — |

Full plan: [docs/VALIDATION_PLAN.md](docs/VALIDATION_PLAN.md)

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 💰 Indicative cost estimate
The submitted VISAI 2027 presentation estimates **approximately ₹1,815 – ₹3,020 per inspection unit**.
- This is the **complete unit budget**, not the price of the ESP32-S3 board alone.
- Actual cost depends on the **board variant, camera compatibility and supplier**.
- Not a verified final expenditure.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## ⚠️ Limitations
- Each trained model covers a small set of defined defect types; new parts need new data.
- Sensitive to lighting and position changes, so a fixed fixture and controlled lighting are part of the design.
- Microcontroller memory limits model size and input resolution.
- A first-line screening aid, not a replacement for certified inspectors.
- All performance figures are targets until measured.

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 📚 References
- Espressif Systems, ESP32-S3 SoC: https://www.espressif.com/en/products/socs/esp32-s3
- Espressif ESP-DL (deep learning on Espressif chips): https://github.com/espressif/esp-dl
- Espressif esp32-camera driver (OV2640 support): https://github.com/espressif/esp32-camera
- TensorFlow Lite for Microcontrollers: https://github.com/tensorflow/tflite-micro
- LiteRT for Microcontrollers overview: https://ai.google.dev/edge/litert/microcontrollers/overview

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:00d4ff,50:7c3aed,100:00d4ff&height=3" width="100%" />

## 👥 Team NEXVISION
**Francis Xavier Engineering College, Tirunelveli · B.E. ECE**
- **Rahul Jayanth Kumar S** (Team Lead) · [LinkedIn](https://www.linkedin.com/in/rahuljayanthkumar/) · [GitHub](https://github.com/rahulsug26ec-bit)
- **Muthumathi M**
- **Manju Sri Valli M**

Competition: **VISAI 2027** · Challenge: **Ashok Leyland PS 01**

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&size=16&duration=4000&pause=1000&color=A78BFA&center=true&vCenter=true&width=500&lines=Build+%3E+Sign+up" />

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00d4ff,50:302b63,100:0f0c29&height=130&section=footer" width="100%" />
