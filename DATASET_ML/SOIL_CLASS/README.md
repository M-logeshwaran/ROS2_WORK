<div align="center">

<img src="../../assets/soil_ensemble_arch.svg" alt="Soil Classifier Dual-Branch Ensemble Architecture" width="100%" />

</div>

# 🌍 `DATASET_ML/SOIL_CLASS/` — Soil Classification Ensemble

> **Navigation:** [← Repository Root](../../README.md) • [← `DATASET_ML/`](../README.md)

Identifies **4 soil types** — **`alluvial_soil`**, **`black_soil`**, **`laterite_soil`**, and **`red_soil`** — by fusing an **EfficientNetV2B0** color/shape backbone with a dedicated **LBP Texture CNN**, trained with **5-fold stratified cross-validation** and protected at runtime by a smart **"Gatekeeper"** validator.

---

## 📁 Files

| File | Lines | Purpose |
| :--- | :---: | :--- |
| `SOIL_ML_TRAIN.py` | ~324 | Full reproducible training pipeline (`SEED=42`): indexes `dataset/<class_name>/`, computes balanced class weights, runs **5-fold `StratifiedKFold`**, trains in 2 stages (4 warmup epochs frozen → up to 25 fine-tune epochs with **BatchNorm frozen** at `lr=1e-4`), saves `model_fold_1.h5` – `model_fold_5.h5`, and prints confusion matrix & classification report per fold. |
| `TEST_SOIL.py` | ~351 | Real-time USB microscope (`CAMERA_INDEX=1`, `1280×720`) inference app with background AI worker thread (~20 FPS), **Gatekeeper** frame filtering, temperature-scaled log-probability 5-fold ensemble (`T=1.25`), and uncertainty checks (confidence, top-1 vs top-2 gap, Shannon entropy). |

---

## 🔒 The "Gatekeeper" Validator (`TEST_SOIL.py`)

Before wasting GPU/CPU time on neural-network inference, `ImageProcessor.validate_sample()` checks every frame in order:

| Check | Rule | Displayed Warning |
| :--- | :--- | :--- |
| **A. Face Check** | OpenCV Haar cascade detects no faces | `FACE DETECTED` |
| **B. Brightness** | Mean grayscale between `40` and `230` | `TOO DARK` / `GLARE DETECTED` |
| **C. Focus / Blur** | Laplacian variance `≥ 60.0` | `FOCUS: <score>` |
| **D. Earth-Tone Color** | Saturation `≥ 20` and Hue in `(0–30)` or `(150–180)` | `GRAYSCALE / NO COLOR` / `INVALID COLOR` |

---

## 📊 Uncertainty & Confidence Checks

After `ModelEnsemble.predict()` averages the temperature-scaled log-probabilities (`TEMPERATURE = 1.25`) across all loaded `model_fold_*.h5` files:

- **`p1 < 0.60`** → `UNCERTAIN` (`LOW CONFIDENCE`)
- **`(p1 - p2) / p1 < 0.15`** → `UNCERTAIN` (`AMBIGUOUS (vs <2nd class>)`)
- **`entropy > 0.85 * ln(4)`** → `UNCERTAIN` (`CONFUSED (High Entropy)`)
- Otherwise → green **`SUCCESS` (`CONFIDENT`)** HUD overlay!

---

## 🚀 How to Train & Run

```powershell
# 1. Arrange your images into:
#    dataset/alluvial_soil/
#    dataset/black_soil/
#    dataset/laterite_soil/
#    dataset/red_soil/

# 2. Train all 5 folds (generates model_fold_1.h5 ... model_fold_5.h5)
python SOIL_ML_TRAIN.py

# 3. Run live microscope classification (change CAMERA_INDEX=0 for built-in webcam)
python TEST_SOIL.py
```

> [!TIP]
> **Smart detail in `SOIL_ML_TRAIN.py`:** Images are flipped/rotated **before** computing LBP texture maps (`P=24, R=3`), so the texture branch always matches the augmented RGB orientation — and BatchNormalization layers stay frozen during Stage 2 fine-tuning so small batches (`BATCH_SIZE=16`) don't corrupt pretrained ImageNet stats.
