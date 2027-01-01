# 🧠 System Architecture (proposed)

> Status: **DESIGN STAGE**. This describes the proposed system. Nothing here is implemented or measured.

## Five-stage pipeline
```mermaid
%%{init: {"theme":"dark","themeVariables":{"primaryColor":"#302b63","primaryTextColor":"#ffffff","primaryBorderColor":"#00d4ff","lineColor":"#00d4ff"}}}%%
flowchart LR
    L["💡 Controlled lighting"] -.-> P(("Component"))
    P --> A["1 · CAPTURE<br/>OV2640"]
    A --> B["2 · PROCESS<br/>crop · resize · normalise"]
    B --> C["3 · INFER<br/>quantised CNN on ESP32-S3"]
    C --> D{"4 · DECIDE<br/>class + confidence"}
    D -->|PASS| G["🟢 Green LED"]
    D -->|ALERT| R["🔴 Red LED + buzzer"]
    D -->|below threshold| M["🟡 Manual verification"]
    D -. Wi-Fi .-> RP["🖥️ Raspberry Pi (optional)<br/>monitoring · logging · defect trends"]
```

| Stage | Proposed behaviour |
|:--|:--|
| 1. CAPTURE | OV2640 captures the automotive component image at a fixed position |
| 2. PROCESS | Crop to the region of interest, resize to the model input, normalise |
| 3. INFER | Lightweight INT8-quantised CNN runs locally on the ESP32-S3 |
| 4. DECIDE | Compare the predicted class and confidence with a threshold |
| 5. INDICATE | PASS (green LED), ALERT (red LED + buzzer), or manual verification |

## Device roles
| Device | Role |
|:--|:--|
| ESP32-S3 | Proposed image processing and **all** AI inference |
| Raspberry Pi | **Optional** central monitoring, logging and defect-trend analysis. Not required for inference |
| Wi-Fi | Communication of inspection results |

## Inference sequence (proposed)
```mermaid
sequenceDiagram
    participant C as Camera
    participant M as ESP32-S3
    participant N as Model
    participant O as Indicators
    participant R as Raspberry Pi (optional)
    C->>M: capture frame
    M->>M: crop + resize + normalise
    M->>N: run inference
    N-->>M: class + confidence
    M->>O: PASS / ALERT / manual check
    M-->>R: result over Wi-Fi
```

## Design choices
| Choice | Reason |
|:--|:--|
| ESP32-S3 | Vector instructions for AI workloads and PSRAM on a low-cost board |
| Small input size (e.g. 96×96) | Fits memory and keeps inference time low |
| INT8 quantisation | Smaller model and faster inference on a microcontroller |
| Confidence threshold | Sends uncertain cases to a person instead of forcing a verdict |
| Wi-Fi to optional Raspberry Pi | Central logging without moving inference off the device |
