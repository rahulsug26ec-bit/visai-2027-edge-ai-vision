# 📏 Testing & Validation Plan

> Status: **planned**. Measurements will be recorded **only after implementation**. No results exist yet, and none will be estimated or invented.

## Parameters
| Parameter | Definition | How it will be measured | Target |
|:--|:--|:--|:--|
| Classification accuracy | Correct predictions / all test images | Held-out test set captured at the station | > 95% |
| Precision (ALERT) | True ALERTs / all ALERTs raised | Confusion matrix on the test set | To be set |
| Recall (ALERT) | True ALERTs / all faulty parts | Confusion matrix on the test set | To be set |
| On-device inference time | Time for one inference on the ESP32-S3 | Timer around the inference call, averaged over 100 runs | < 1 s |
| False-alert rate | Good parts flagged ALERT / all good parts | Run known-good parts through the station | To be set |
| Repeatability | Same result for the same part across repeats | Re-test each part several times under controlled lighting and positioning | To be set |

## Conditions
- Fixed camera height and angle, controlled lighting
- Test images are never used for training
- Every number published will state the test conditions and sample size

## Results
| Parameter | Measured |
|:--|:--|
| All | — (pending implementation) |
