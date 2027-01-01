# 📸 Software & AI Workflow (proposed)

> Status: **DESIGN STAGE**. No images collected and no model trained yet. Numbers below are targets, not results.

## Workflow
1. **Image collection and labelling** – same camera, angle, background and lighting as the station
2. **Lightweight CNN training** – small CNN or transfer learning (e.g. MobileNet-style)
3. **Model validation** – on a held-out test set never used for training
4. **Optimisation and INT8 quantisation**
5. **ESP32-S3 deployment** – TensorFlow Lite for Microcontrollers or ESP-DL
6. **On-device inference testing**

## Dataset plan
- Classes: `pass` and `alert` (component missing, incorrect orientation, or a defined visible defect)
- Target: 300+ images per class to start
- Split: 70% train · 15% validation · 15% test
- A short `dataset/README` will describe how images were captured (only once real images exist)

## Targets (not results)
| Metric | Target | Measured |
|:--|:--|:--|
| Classification accuracy | > 95% | — |
| On-device inference time | < 1 s | — |
| Model fits flash / PSRAM | yes | — |

See [VALIDATION_PLAN.md](VALIDATION_PLAN.md) for how these will be measured.
