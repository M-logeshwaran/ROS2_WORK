# 📸 `DATASET_ML/` — Dataset Capture & Vision Classifiers

> **Navigation:** [← Repository Root](../README.md)

Everything needed to collect clean training images from a camera and train/run computer-vision models for **rocks** and **soils**.

---

## 📁 Contents

| File / Folder | Purpose |
| :--- | :--- |
| `DATASET_COLLECT.py` | OpenCV live camera capture tool that saves **sharp frames only** at up to `10 FPS` using Laplacian variance blur filtering. |
| [**`ROCK_CLASS/`**](./ROCK_CLASS/README.md) | 4×4 tiled **YOLOv8** rock detection + **MobileNetV2 / Color / LBP** fusion classifier + pretrained weights (`ROCK_DETECT_YOLO.pt`, `rock_classifier_3_.zip`). |
| [**`SOIL_CLASS/`**](./SOIL_CLASS/README.md) | **5-fold EfficientNetV2B0 + LBP Texture CNN** ensemble with a real-time USB microscope "Gatekeeper" validator. |

---

## 📄 How `DATASET_COLLECT.py` Works

```mermaid
flowchart LR
    CAM["VideoCapture(CAMERA_INDEX=1)"] --> KEY{"Pressed 's'?"}
    KEY -->|"Recording ON"| RATE["Wait 1 / 10 FPS (0.1s)"]
    RATE --> BLUR["is_image_sharp()\nLaplacian variance ≥ 120.0"]
    BLUR -->|"Sharp"| SAVE["Save dataset_images/img_XXXXXX.jpg\nShow green 'SAVED'"]
    BLUR -->|"Blurry"| SKIP["Skip frame\nShow red 'BLUR'"]
```

### Quick Controls & Tunable Settings

| Setting / Key | Default | What It Controls |
| :--- | :---: | :--- |
| `SAVE_DIR` | `"dataset_images"` | Output folder created automatically if missing |
| `CAMERA_INDEX` | `1` | `1` for external USB camera/microscope (`0` for built-in webcam) |
| `TARGET_FPS` | `10` | Maximum images saved per second |
| `BLUR_THRESHOLD` | `120.0` | Minimum Laplacian sharpness score (raise for crisper shots, lower for dimmer scenes) |
| Press **`s`** | Toggle | Start / pause recording |
| Press **`q`** | Quit | Close camera and exit cleanly |

---

## 🔧 How to Reuse It for Any ML Project

Change `SAVE_DIR` to each class name (e.g., `"dataset/red_soil"`, `"dataset/black_soil"`), press `s`, slowly move the camera around your object, and you automatically build a clean, blur-free training folder ready for YOLO or Keras!
