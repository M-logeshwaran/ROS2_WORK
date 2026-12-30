<p align="center">
  <img src="./assets/banner.svg" alt="ROS2_WORK Animated Banner" width="100%" />
</p>

# ROS2_WORK
## ROS 2 Rover Modules, Rock/Soil ML Classifiers, Joystick Control & PDF Reporting

[![ROS 2](https://img.shields.io/badge/ROS_2-rclpy-22314E.svg?style=flat-square&logo=ros)](https://docs.ros.org/)
[![Vision](https://img.shields.io/badge/CV-YOLOv8_%7C_OpenCV-06B6D4.svg?style=flat-square)](https://github.com/ultralytics/ultralytics)
[![ML](https://img.shields.io/badge/Deep_Learning-TensorFlow_%2F_Keras-FF6F00.svg?style=flat-square&logo=tensorflow)](https://www.tensorflow.org/)
[![PDF](https://img.shields.io/badge/Reporting-PyMuPDF_(fitz)-3B82F6.svg?style=flat-square)](https://pymupdf.readthedocs.io/)

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [System Architecture](#2-system-architecture)
3. [Data & Inference Flow](#3-data--inference-flow)
4. [Branch & Repository Structure](#4-branch--repository-structure)
5. [Detailed Module & File Inventory (`main1`)](#5-detailed-module--file-inventory-main1)
6. [Installation & Execution Guide](#6-installation--execution-guide)
7. [Status & License](#7-status--license)

---

## 1. Executive Summary

**ROS2_WORK** collects the foundational robotics, computer vision, machine learning, and automated reporting modules developed while enhancing a college rover platform with **ROS 2**.

It covers three primary subsystems on branch **`main1`**:
1. **`DATASET_ML/`**: Webcam dataset collector plus **Rock Classification** (`YOLOv8` + `MobileNetV2` transfer learning) and **Soil Classification** (TensorFlow/Keras training & threaded live inference).
2. **`JOYSTICK_SIMULATION/`**: Pygame controller button mapping and visual feedback using Matplotlib.
3. **`REPORT_NODE/`**: Automated mission report PDF generation both standalone (`PyMuPDF` / `PIL`) and integrated as a live **ROS 2 `rclpy` node** subscribing to `std_msgs/String`.

<p align="center">
  <img src="./assets/architecture.svg" alt="ROS2_WORK Animated Pipeline" width="100%" />
</p>

---

## 2. System Architecture

```mermaid
flowchart TD
    subgraph MAIN ["branch: main (Docs Hub)"]
        M_README["README.md + assets/"]
    end

    subgraph ML ["DATASET_ML/"]
        COL["DATASET_COLLECT.py (OpenCV Capture)"]
        ROCK["ROCK_CLASS/
FINAL_TRAIN_CODE (1).py (MobileNetV2)
FINAL_TEST_CODE (1).py (YOLO + Keras)
ROCK_DETECT_YOLO.pt"]
        SOIL["SOIL_CLASS/
SOIL_ML_TRAIN.py (324L)
TEST_SOIL.py (Threaded Live Test)"]
        COL --> ROCK & SOIL
    end

    subgraph JOY ["JOYSTICK_SIMULATION/"]
        JS["JOYSTICK_BUTTON_MAPPING.py (Pygame + Matplotlib)"]
        IMG["JOY_IMG_USED/ (CAR.jpeg, BIKE.jpeg)"]
    end

    subgraph RPT ["REPORT_NODE/"]
        NORM["NORMAL_REPORT_GENERATION.py (PyMuPDF + PIL)"]
        ROSN["ROS_REPORT_GENERATION.py (rclpy Node)"]
    end

    ROCK & SOIL --> ROSN
    JS -.->|"Teleop Mapping"| ROSN
```

---

## 3. Data & Inference Flow

```mermaid
sequenceDiagram
    autonumber
    participant Cam as Rover Camera
    participant YOLO as YOLOv8 (ROCK_DETECT_YOLO.pt)
    participant CNN as Keras MobileNetV2 / Soil CNN
    participant ROS as ROS_REPORT_GENERATION.py (rclpy)
    participant PDF as Mission PDF (PyMuPDF)

    Cam->>YOLO: Live frame
    YOLO->>CNN: Cropped rock/soil ROI
    CNN-->>ROS: Publish classification summary (std_msgs/String)
    ROS->>PDF: Append timestamped entry & embedded snapshot
```

---

## 4. Branch & Repository Structure

```text
ROS2_WORK/
├── [branch: main]
│   ├── README.md                                # Master documentation
│   └── assets/
│       ├── banner.svg                           # Animated hero banner
│       └── architecture.svg                     # Animated pipeline diagram
│
└── [branch: main1]
    ├── DATASET_ML/
    │   ├── DATASET_COLLECT.py                   # Interactive OpenCV dataset capture (80L)
    │   ├── ROCK_CLASS/
    │   │   ├── FINAL_TRAIN_CODE (1).py          # MobileNetV2 transfer learning trainer (149L)
    │   │   ├── FINAL_TEST_CODE (1).py           # YOLOv8 + Keras live tester (154L)
    │   │   ├── ROCK_DETECT_YOLO.pt              # Trained YOLOv8 weights
    │   │   └── rock_classifier_3_.zip           # Archived classifier bundle
    │   └── SOIL_CLASS/
    │       ├── SOIL_ML_TRAIN.py                 # Soil CNN training pipeline (324L)
    │       └── TEST_SOIL.py                     # Threaded live soil inference (351L)
    ├── JOYSTICK_SIMULATION/
    │   ├── JOYSTICK_BUTTON_MAPPING.py           # Pygame joystick button mapper (50L)
    │   └── JOY_IMG_USED/ (BIKE.jpeg, CAR.jpeg)
    └── REPORT_NODE/
        ├── NORMAL_REPORT_GENERATION.py          # Standalone PDF report generator (139L)
        └── ROS_REPORT_GENERATION.py             # ROS 2 rclpy subscriber PDF node (229L)
```

---

## 5. Detailed Module & File Inventory (`main1`)

| File | Lines | Core Stack | Description |
| :--- | :---: | :--- | :--- |
| `DATASET_ML/DATASET_COLLECT.py` | 80 | `cv2`, `os`, `time` | Captures labeled training images to disk via webcam |
| `DATASET_ML/ROCK_CLASS/FINAL_TRAIN_CODE (1).py` | 149 | `tensorflow`, `MobileNetV2` | Fine-tunes MobileNetV2 for rock class prediction |
| `DATASET_ML/ROCK_CLASS/FINAL_TEST_CODE (1).py` | 154 | `cv2`, `ultralytics`, `keras` | Dual-stage detection + classification using `ROCK_DETECT_YOLO.pt` |
| `DATASET_ML/SOIL_CLASS/SOIL_ML_TRAIN.py` | 324 | `cv2`, `os`, `random`, `math` | End-to-end soil dataset preprocessing and model training |
| `DATASET_ML/SOIL_CLASS/TEST_SOIL.py` | 351 | `cv2`, `numpy`, `tensorflow`, `threading` | Real-time multithreaded soil classification |
| `JOYSTICK_SIMULATION/JOYSTICK_BUTTON_MAPPING.py` | 50 | `pygame`, `matplotlib` | Reads controller buttons and renders status imagery |
| `REPORT_NODE/NORMAL_REPORT_GENERATION.py` | 139 | `fitz` (PyMuPDF), `PIL` | Generates formatted PDF inspection reports locally |
| `REPORT_NODE/ROS_REPORT_GENERATION.py` | 229 | `rclpy`, `std_msgs.msg`, `threading` | Subscribes to ROS 2 telemetry topics and generates live PDF reports |

---

## 6. Installation & Execution Guide

```bash
git clone https://github.com/M-logeshwaran/ROS2_WORK.git
cd ROS2_WORK && git checkout main1

# Python dependencies (ML + Reporting + Joystick)
pip install opencv-python numpy ultralytics tensorflow pymupdf pillow pygame matplotlib

# Run ROS 2 report node (requires sourced ROS 2 workspace)
source /opt/ros/<distro>/setup.bash
python3 REPORT_NODE/ROS_REPORT_GENERATION.py
```

---

## 7. Status & License
> [!NOTE]
> Maintained by **M-logeshwaran** as part of the rover R&D progression leading up to [MINING_MONITOR_ROVER](https://github.com/M-logeshwaran/MINING_MONITOR_ROVER).
