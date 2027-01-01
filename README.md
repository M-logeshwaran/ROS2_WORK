<div align="center">

<img src="./assets/ros2_hero.svg" alt="ROS2_WORK Animated Banner" width="100%" />

# 🪐 ROS2_WORK

**Robotics, computer-vision, and ROS 2 science tools built for planetary rover missions and field testing.**

[![ROS 2](https://img.shields.io/badge/ROS%202-rclpy-38bdf8?style=for-the-badge&logo=ros&logoColor=white)](./REPORT_NODE/README.md)
[![Python](https://img.shields.io/badge/Python-3.x-facc15?style=for-the-badge&logo=python&logoColor=black)](./DATASET_ML/README.md)
[![AI Vision](https://img.shields.io/badge/ML-YOLOv8%20%7C%20TensorFlow%20Keras-fb923c?style=for-the-badge)](./DATASET_ML/README.md)
[![Reports](https://img.shields.io/badge/PDF-PyMuPDF%20(fitz)-4ade80?style=for-the-badge)](./REPORT_NODE/README.md)

[Quick Start](#-quick-start) • [Modules](#-modules-overview) • [Architecture](#-mission-architecture) • [Repository Map](#-repository-map) • [Improve & Extend](#-how-to-use--improve-it-for-yourself)

</div>

---

## What is this?
A practical collection of **Python & ROS 2 scripts** used on a rover/field robotics setup:

- **Dataset & ML (`DATASET_ML`)**: capture sharp camera frames automatically, detect & classify **rocks** (`gravel`, `pebble`, `red_brick`, `unknown`), and identify **soil types** (`alluvial`, `black`, `laterite`, `red`) from a live USB microscope.
- **Joystick Simulation (`JOYSTICK_SIMULATION`)**: test a physical gamepad's axes and buttons on a live 2D plot before connecting it to a real rover.
- **Report Node (`REPORT_NODE`)**: receive rover GPS, atmosphere, soil, rock, and camera images over ROS 2 topics and generate a ready-to-share A4 PDF science report (`Site_Analysis_Report_Final.pdf`).

## Which part do I need?
- I want to collect clean images from a webcam/USB camera → [open `DATASET_COLLECT.py` guide](./DATASET_ML/README.md)
- I want to detect & classify rocks (with pretrained YOLOv8 weights) → [open `ROCK_CLASS/`](./DATASET_ML/ROCK_CLASS/README.md)
- I want to train or run the live soil microscope classifier → [open `SOIL_CLASS/`](./DATASET_ML/SOIL_CLASS/README.md)
- I want to test joystick axes & buttons quickly → [open `JOYSTICK_SIMULATION/`](./JOYSTICK_SIMULATION/README.md)
- I want to generate PDF site reports (standalone or via ROS 2) → [open `REPORT_NODE/`](./REPORT_NODE/README.md)

---

## ⚡ Quick Start

### Get the code
```powershell
git clone https://github.com/M-logeshwaran/ROS2_WORK.git
cd ROS2_WORK
```

<details open>
<summary><b>1. Install Python dependencies (for ML, Joystick & standalone PDF)</b></summary>

```powershell
pip install opencv-python numpy tensorflow scikit-image scikit-learn scipy pandas ultralytics pygame matplotlib pymupdf pillow
```
*(For `REPORT_NODE/ROS_REPORT_GENERATION.py`, also run inside a sourced **ROS 2** environment with `rclpy` and `std_msgs` installed.)*
</details>

<details>
<summary><b>2. Run any module directly</b></summary>

```powershell
# Capture sharp images at 10 FPS (press 's' to record, 'q' to quit)
python DATASET_ML/DATASET_COLLECT.py

# Test live soil classifier (requires model_fold_1..5.h5 in cwd)
python DATASET_ML/SOIL_CLASS/TEST_SOIL.py

# Generate a sample PDF report without ROS 2
python REPORT_NODE/NORMAL_REPORT_GENERATION.py

# Start the ROS 2 workstation report subscriber node
python REPORT_NODE/ROS_REPORT_GENERATION.py
```
</details>

---

## 🌟 Modules Overview

| Folder | Main Purpose | Frameworks & Libraries | Key Outputs / Assets |
| :--- | :--- | :--- | :--- |
| [**`DATASET_ML/`**](./DATASET_ML/README.md) | Blur-filtered webcam dataset capture (`Laplacian ≥ 120.0`) | OpenCV | `dataset_images/img_XXXXXX.jpg` |
| [**`DATASET_ML/ROCK_CLASS/`**](./DATASET_ML/ROCK_CLASS/README.md) | 4×4 tiled YOLOv8 rock detector + 3-branch MobileNetV2 fusion classifier + 5-judge voting | Ultralytics YOLO, TensorFlow Keras, OpenCV, `scikit-image` | Pretrained `ROCK_DETECT_YOLO.pt` (~6.3 MB) & `rock_classifier_3_.zip` (~24.2 MB) |
| [**`DATASET_ML/SOIL_CLASS/`**](./DATASET_ML/SOIL_CLASS/README.md) | 5-fold EfficientNetV2B0 + LBP Texture CNN ensemble with live microscope "Gatekeeper" | TensorFlow Keras, OpenCV, `scikit-image`, `scikit-learn`, SciPy | `model_fold_1.h5` – `model_fold_5.h5` + live OpenCV HUD |
| [**`JOYSTICK_SIMULATION/`**](./JOYSTICK_SIMULATION/README.md) | 2D live joystick tester moving a sprite across `[-1, 1]` axes with button toggle | `pygame`, `matplotlib` | Live grid window + sample sprites in [`JOY_IMG_USED/`](./JOYSTICK_SIMULATION/JOY_IMG_USED/README.md) |
| [**`REPORT_NODE/`**](./REPORT_NODE/README.md) | Automated A4 Site Analysis PDF generator (standalone & ROS 2 workstation node) | ROS 2 (`rclpy`, `std_msgs`), PyMuPDF (`fitz`), Pillow | `Site_Analysis_Report_Final.pdf` |

---

## 🧱 Mission Architecture

<img src="./assets/ros2_pipeline_flow.svg" alt="ROS2_WORK Animated Mission Pipeline" width="100%" />

```mermaid
flowchart LR
    CAM["USB Camera / Microscope"] --> CAP["DATASET_COLLECT.py\n(Blur filter ≥ 120.0)"]
    CAP --> ROCK["ROCK_CLASS\nYOLOv8 + MobileNetV2 Fusion"]
    CAP --> SOIL["SOIL_CLASS\nEfficientNetV2B0 + LBP CNN"]
    ROCK --> JET["Jetson / Rover Publisher"]
    SOIL --> JET
    SENS["GPS / Weather / Soil Sensors"] --> JET
    JET -->|"/pdf_data (JSON + base64 imgs)"| NODE["ROS 2 pdf_node\n(REPORT_NODE)"]
    OP["Operator ('c')"] --> NODE
    NODE -->|"/approve ('c')"| JET
    NODE --> PDF["Site_Analysis_Report_Final.pdf"]
```

---

## 📂 Repository Map

Click any folder to open its dedicated, beginner-friendly **`README.md`**:

```text
ROS2_WORK/
├── README.md                                  ← You are here (full suite guide)
├── assets/                                    ← Brand-new animated SVG diagrams ([README](./assets/README.md))
│   ├── ros2_hero.svg
│   ├── ros2_pipeline_flow.svg
│   ├── rock_fusion_arch.svg
│   ├── soil_ensemble_arch.svg
│   ├── joystick_sim_diagram.svg
│   └── report_node_sequence.svg
├── DATASET_ML/                                ← Sharp-frame dataset capture ([README](./DATASET_ML/README.md))
│   ├── DATASET_COLLECT.py
│   ├── ROCK_CLASS/                            ← YOLOv8 + MobileNetV2 fusion rocks ([README](./DATASET_ML/ROCK_CLASS/README.md))
│   │   ├── FINAL_TRAIN_CODE (1).py
│   │   ├── FINAL_TEST_CODE (1).py
│   │   ├── ROCK_DETECT_YOLO.pt
│   │   └── rock_classifier_3_.zip
│   └── SOIL_CLASS/                            ← EfficientNetV2 + LBP 5-fold soil ([README](./DATASET_ML/SOIL_CLASS/README.md))
│       ├── SOIL_ML_TRAIN.py
│       └── TEST_SOIL.py
├── JOYSTICK_SIMULATION/                       ← Gamepad 2D axis & button tester ([README](./JOYSTICK_SIMULATION/README.md))
│   ├── JOYSTICK_BUTTON_MAPPING.py
│   └── JOY_IMG_USED/                          ← Sprite images ([README](./JOYSTICK_SIMULATION/JOY_IMG_USED/README.md))
│       ├── BIKE.jpeg
│       └── CAR.jpeg
└── REPORT_NODE/                               ← Standalone & ROS 2 PDF reporter ([README](./REPORT_NODE/README.md))
    ├── NORMAL_REPORT_GENERATION.py
    └── ROS_REPORT_GENERATION.py
```

---

## 🔧 How to Use & Improve It for Yourself

- **Fix quick gotchas before running:** Each folder README highlights real path/key notes found in the scripts (such as hardcoded Windows paths in `ROCK_CLASS/`, the `.png` vs `.jpeg` filename mismatch in `JOYSTICK_SIMULATION/`, and missing spectroscopic/stratigraphic draw calls in `ROS_REPORT_GENERATION.py`).
- **Train on your own classes:** Drop your own image folders inside a `dataset/` directory and run `SOIL_ML_TRAIN.py` or `FINAL_TRAIN_CODE (1).py` — the dual-branch RGB + LBP texture architecture works great for **crops, defects, minerals, or surface inspection**!
- **Reuse the Gatekeeper filter:** Copy `ImageProcessor.validate_sample()` from `TEST_SOIL.py` into any webcam ML app to skip blurry, dark, glared, or irrelevant frames before wasting GPU cycles.
- **Upgrade `REPORT_NODE` into a full ROS 2 package:** Wrap `ROS_REPORT_GENERATION.py` with `package.xml` + `setup.py` (`ament_python`) so you can launch it with `ros2 run` and `ros2 launch`.
- **Save bandwidth on rover links:** Replace base64-encoded PNG strings inside `/pdf_data` JSON with `sensor_msgs/CompressedImage` topics when streaming over weak field Wi-Fi.
