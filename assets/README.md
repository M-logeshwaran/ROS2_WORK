# 🎨 `assets/` — Animated Diagrams & Banners

> **Navigation:** [← Repository Root](../README.md)

All **6 brand-new animated SVG visuals** used across `ROS2_WORK`. Built with pure SVG + SMIL animations and zero external scripts, so they render crisply on GitHub in both light and dark modes.

---

## 📁 File Purpose

| File | Dimensions | Shows | Used In |
| :--- | :---: | :--- | :--- |
| `ros2_hero.svg` | `1200×340` | Mars rover orbital hero banner with rotating radar rings & live `/pdf_data` pill | [Root `README.md`](../README.md) |
| `ros2_pipeline_flow.svg` | `1180×310` | End-to-end Capture → Rock/Soil AI → ROS 2 `pdf_node` → PDF report pipeline | [Root `README.md`](../README.md) |
| `rock_fusion_arch.svg` | `1120×250` | 4×4 tiled YOLOv8 + 3-branch MobileNetV2/Color/LBP fusion + 5-judge voting | [`DATASET_ML/ROCK_CLASS/README.md`](../DATASET_ML/ROCK_CLASS/README.md) |
| `soil_ensemble_arch.svg` | `1120×250` | Gatekeeper checks + EfficientNetV2B0/LBP CNN + 5-fold ensemble & entropy gate | [`DATASET_ML/SOIL_CLASS/README.md`](../DATASET_ML/SOIL_CLASS/README.md) |
| `joystick_sim_diagram.svg` | `960×220` | `[-1, 1]` X/Y sprite grid, buttons `0` & `11`, and image path note | [`JOYSTICK_SIMULATION/README.md`](../JOYSTICK_SIMULATION/README.md) |
| `report_node_sequence.svg` | `1100×260` | Operator ↔ `pdf_node` ↔ Jetson/Rover handshake on `/approve` & `/pdf_data` | [`REPORT_NODE/README.md`](../REPORT_NODE/README.md) |
