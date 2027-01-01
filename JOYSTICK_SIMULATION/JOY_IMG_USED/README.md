# 📷 `JOYSTICK_SIMULATION/JOY_IMG_USED/` — Sprite Images

> **Navigation:** [← Repository Root](../../README.md) • [← `JOYSTICK_SIMULATION/`](../README.md)

Image sprites displayed on the `matplotlib` `[-1, 1]` plot inside [`../JOYSTICK_BUTTON_MAPPING.py`](../README.md).

---

## 📁 File Inventory

| File | Size | Role in Simulation |
| :--- | :---: | :--- |
| `BIKE.jpeg` | ~88 KB | Default sprite (`img1`) — shown on startup and after every second press of Button `11`. |
| `CAR.jpeg` | ~128 KB | Alternate sprite (`img2`) — toggled on when pressing Button `11`. |

> [!WARNING]
> **Filename & case note:** Both files are **uppercase `.jpeg`**, whereas `JOYSTICK_BUTTON_MAPPING.py` currently references lowercase `Joy_img_used/car.png` and `Joy_img_used/bike.png`. Update those two paths to `'JOY_IMG_USED/CAR.jpeg'` and `'JOY_IMG_USED/BIKE.jpeg'` (or rename/convert copies) before running.
