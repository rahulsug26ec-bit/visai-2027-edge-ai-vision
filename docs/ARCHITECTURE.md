# 🧠 System Architecture

> Status: **design stage**. This describes the planned system. Nothing here is a measured result.

## Block diagram
```mermaid
%%{init: {"theme":"dark","themeVariables":{"primaryColor":"#302b63","primaryTextColor":"#ffffff","primaryBorderColor":"#00d4ff","lineColor":"#00d4ff"}}}%%
flowchart LR
    L[💡 LED ring light] -.uniform light.-> P((Part))
    P --> CAM[📷 OV2640]
    CAM -->|DVP| MCU[ESP32-S3<br/>8 MB PSRAM]
    MCU --> PRE[Resize + grayscale/RGB<br/>96×96]
    PRE --> NN[int8 CNN<br/>TFLite Micro / ESP-DL]
    NN --> DEC{PASS / DEFECT}
    DEC --> IO[🟢🔴 LEDs + buzzer]
    DEC --> OLED[📟 OLED I2C]
    DEC -->|MQTT over Wi-Fi| BRK[(Broker)]
    BRK --> DASH[🖥️ Dashboard]
```

## Inference pipeline (planned)
```mermaid
sequenceDiagram
    participant C as Camera
    participant M as ESP32-S3
    participant N as Model
    participant O as Outputs
    C->>M: capture frame
    M->>M: crop + resize to 96×96
    M->>N: run inference
    N-->>M: class + confidence
    M->>O: LED / buzzer / OLED
    M-->>O: publish result (MQTT)
```

## Design choices
| Choice | Why |
|:--|:--|
| ESP32-S3 | AI vector instructions + PSRAM at ~₹1,000 |
| 96×96 input | fits RAM and keeps latency low |
| int8 quantisation | ~4× smaller model, faster on MCU |
| MQTT | lightweight, standard for IoT dashboards |
