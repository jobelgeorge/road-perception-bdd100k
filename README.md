# Road Scene Perception on BDD100K

Object detection and tracking on dashcam images, with results measured separately for each weather condition and time of day.

Status: work in progress, step 1 of 7 (data exploration).

## Data
BDD100K (Yu et al., CVPR 2020). The images are not stored in this repository. Use of the data is subject to the BDD100K license.

## Plan
1. Data exploration
2. IoU, NMS and mAP written from scratch
3. Baseline detector
4. Results by condition and improvements
5. Multi-object tracking
6. ONNX export and quantization
7. API, Docker and demo