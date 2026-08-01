# -Computer-Vision-Object-Detection-Framework-Using-Yolo-
# Object Detection Framework for COCO128 Class Optimization Using YOLOv8 Architecture

An end-to-end computer vision pipeline utilizing the state-of-the-art **YOLOv8** architecture to perform object detection across the **COCO128** dataset. This project evaluates how specific hyperparameter adaptations affect spatial localization and class recognition metrics under restricted local CPU hardware environments, providing a baseline architecture suitable for embedded systems or edge-computing workflows.

---

## 🚀 System Topology 

fsdfs

```text
 [Raw Downloaded Data] ──► [YOLO Structural Audit] ──► [Train/Val/Test Splitting]
                                                                  │
 [Ultralytics Engine Runtime] ◄── [YAML Local Mapping] ◄──────────┘
              │
              └─► In-Flight Stochastic Mosaic & Colorspace Augmentations
