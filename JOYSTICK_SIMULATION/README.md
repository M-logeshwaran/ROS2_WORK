<div align="center">

<img src="../assets/joystick_sim_diagram.svg" alt="Joystick Simulation 2D Grid Diagram" width="100%" />

</div>

# 🎮 `JOYSTICK_SIMULATION/` — Gamepad 2D Tester

> **Navigation:** [← Repository Root](../README.md) • [Sprites (`JOY_IMG_USED/`)](./JOY_IMG_USED/README.md)

A tiny, quick sanity-check script using **`pygame`** and **`matplotlib`** to confirm that a connected USB joystick/gamepad reads cleanly before wiring it up to a rover's teleop node.

---

## 📁 Contents

| Item | Purpose |
| :--- | :--- |
| `JOYSTICK_BUTTON_MAPPING.py` | Polls `Joystick(0)`, prints raw axes `(0, 1)`, integrates position `cx, cy` clamped inside `[-1, 1]`, and renders a live moving vehicle sprite on a grid. |
| [**`JOY_IMG_USED/`**](./JOY_IMG_USED/README.md) | Holds the two sprite images (`BIKE.jpeg` and `CAR.jpeg`). |

---

## 🎮 Controls Mapped in Code

| Input | Code | Effect |
| :--- | :--- | :--- |
| **Axis `0`** | `cx += x * 0.05` | Move sprite left / right (clamped `[-1, 1]`) |
| **Axis `1`** | `y = -js.get_axis(1)` | Move sprite up / down (inverted so stick up = +Y) |
| **Button `11`** | Toggle `img` / counter `c` | Switch between `img1` (bike) and `img2` (car) |
| **Button `0`** | `r = False` | Exit the simulation loop cleanly |

---

## 🚨 Fix This Path Before Running!

Lines `9–10` of `JOYSTICK_BUTTON_MAPPING.py` read:
```python
img2 = mpimg.imread('Joy_img_used/car.png')
img1 = mpimg.imread('Joy_img_used/bike.png')
```
But the actual folder and files in this repository are **`JOY_IMG_USED/CAR.jpeg`** and **`JOY_IMG_USED/BIKE.jpeg`**! Update lines `9–10` to match (especially important on Linux/ROS 2, where paths are case-sensitive):
```python
img2 = mpimg.imread('JOY_IMG_USED/CAR.jpeg')
img1 = mpimg.imread('JOY_IMG_USED/BIKE.jpeg')
```

Then run:
```powershell
pip install pygame matplotlib
cd JOYSTICK_SIMULATION
python JOYSTICK_BUTTON_MAPPING.py
```
