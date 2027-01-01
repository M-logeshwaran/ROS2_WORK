<div align="center">

<img src="../../assets/rock_fusion_arch.svg" alt="Rock Classifier 3-Branch Fusion Architecture" width="100%" />

</div>

# 🪨 `DATASET_ML/ROCK_CLASS/` — Rock Detection & Classification

> **Navigation:** [← Repository Root](../../README.md) • [← `DATASET_ML/`](../README.md)

Detects individual rocks inside a high-resolution image using **4×4 tiled YOLOv8**, then classifies each rock crop into **`gravel`**, **`pebble`**, **`red_brick`**, or **`unknown`** with a custom **3-branch fusion neural network** and **5-judge majority voting**.

---

## 📁 File Inventory

| File | Size | Purpose |
| :--- | :---: | :--- |
| `FINAL_TRAIN_CODE (1).py` | ~4.8 KB | Trains the 3-branch fusion model (`MobileNetV2` + 6-dim RGB/HSV color + 10-dim uniform LBP histogram) in 2 stages: frozen head (`45` epochs, `lr=1e-3`, label smoothing `0.04`) → fine-tune top `50` layers (`15` epochs, `lr=1e-4`). Saves `rock_classifier_best.h5` & `rock_classifier_final.h5`. |
| `FINAL_TEST_CODE (1).py` | ~4.8 KB | Production inference pipeline: splits input image into a `4×4` grid, runs YOLOv8 (`conf=0.15`, `iou=0.4`) per tile, runs **5-judge test-time augmentation (TTA)** on each crop, applies smart override rules, draws bounding boxes, saves `output.jpg`, and prints a per-class rock count summary. |
| `ROCK_DETECT_YOLO.pt` | ~6.3 MB | Pretrained Ultralytics **YOLOv8** rock detector weights ready to plug into inference. |
| `rock_classifier_3_.zip` | ~24.2 MB | Packaged rock classifier archive/model bundle. |

---

## 🧠 Why 3-Branch Fusion + 5 Judges?

- **MobileNetV2 (RGB `224×224×3`):** learns overall shape and macro surface cues.
- **Color Stats (6 dims):** mean `R, G, B` + mean `H, S, V` helps separate reddish brick from gray gravel.
- **LBP Histogram (10 dims):** `local_binary_pattern(..., P=8, R=1, "uniform")` captures micro-roughness.
- **5 Judges (TTA voting):** predicts on 5 versions of every crop — *original*, *80% center crop*, *horizontal flip*, *brighter (+15)*, and *darker (-15)* — then takes the majority vote.
- **Smart Override:**
  - If voted `red_brick` with `avg_conf < 0.85`, checks `red_ratio < 1.05` and `Laplacian var > 260` → safely corrects to **`gravel`**.
  - If `avg_conf < 0.45` → marks **`unknown`** (draws green box without a misleading label).

---

## 🚨 Important Path Note Before Running

Both Python scripts currently contain hardcoded Windows paths:

| Script | Line(s) | Hardcoded Path | Replace With |
| :--- | :---: | :--- | :--- |
| `FINAL_TRAIN_CODE (1).py` | `17` | `C:\Users\Sanjay\Downloads\ROCK_FINAL\dataset _used\dataset` | Your local dataset folder with 4 class subfolders |
| `FINAL_TEST_CODE (1).py` | `9–12` | `C:\Users\Sanjay\Downloads\ROCK_FINAL\...` | Path to `./ROCK_DETECT_YOLO.pt`, extracted `.h5` model, input image, and desired output path |

### How to Run Inference
```powershell
pip install opencv-python numpy ultralytics tensorflow scikit-image
# 1. Unzip rock_classifier_3_.zip to get your .h5 classifier model
# 2. Update YOLO_MODEL, H5_MODEL, INPUT_IMG, OUTPUT_IMG inside FINAL_TEST_CODE (1).py
python "FINAL_TEST_CODE (1).py"
```

> [!TIP]
> Notice the filename includes a space and `(1)` — always wrap it in quotes when running from a terminal!
