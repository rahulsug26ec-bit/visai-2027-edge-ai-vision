# 📸 Dataset & Model

> Status: **planned method**. No dataset collected and no model trained yet. Numbers below are targets, not results.

## Dataset plan
- 2 classes: `pass`, `defect` (one simple, clearly visible defect type first)
- 300+ images per class, captured with the same camera, angle, background and lighting as deployment
- Split: 70% train · 15% validation · 15% test (test images never used for training)
- Stored in `dataset/` with a short `README` describing how each image was taken

## Model plan
| Step | Plan |
|:--|:--|
| Tool | Edge Impulse (free tier) or TensorFlow → TFLite Micro |
| Input | 96×96 |
| Architecture | MobileNetV2-style transfer learning |
| Quantisation | int8 |
| Deploy | Arduino library / ESP-DL on ESP32-S3 |

## What will be measured (and published only when measured)
| Metric | Target | Measured |
|:--|:--|:--|
| Test accuracy | > 95% | — |
| Inference latency | < 1,000 ms | — |
| Model size (flash) | fits on board | — |
| Peak RAM | fits PSRAM | — |
