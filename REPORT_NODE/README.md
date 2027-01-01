<div align="center">

<img src="../assets/report_node_sequence.svg" alt="ROS2 Report Node Handshake Sequence" width="100%" />

</div>

# 📄 `REPORT_NODE/` — Automated Site Analysis PDF Generator

> **Navigation:** [← Repository Root](../README.md)

Generates a clean A4 **`Site_Analysis_Report_Final.pdf`** combining GPS coordinates, atmospheric readings, soil & rock microscope photos, classifications, spectroscopy, and stratigraphic notes using **PyMuPDF (`fitz`)**. Includes both a **standalone offline script** and a **live ROS 2 workstation node**.

---

## 📁 Files

| File | Lines | Mode | Purpose |
| :--- | :---: | :---: | :--- |
| `NORMAL_REPORT_GENERATION.py` | ~139 | Standalone Python | Builds `Site_Analysis_Report_Final.pdf` immediately from a hardcoded sample `data` dict (plus optional `logo.png`, `site1.png`, `soil.png`, `rock.png` if present in the working directory). Great for testing PDF layout without ROS 2! |
| `ROS_REPORT_GENERATION.py` | ~229 | ROS 2 (`rclpy`) | Defines `pdf_node` — waits for operator confirmation (`c`), publishes `'c'` to **`/approve`**, listens for JSON packets & base64 images on **`/pdf_data`**, and automatically renders `Site_Analysis_Report_Final.pdf` once all **22 data fields** and **3 images** arrive. |

---

## 📡 ROS 2 Topics & Payload Contract (`ROS_REPORT_GENERATION.py`)

| Topic | Direction | Type | Payload |
| :--- | :---: | :--- | :--- |
| `/approve` | Publish | `std_msgs/String` | `'c'` when operator approves report creation |
| `/pdf_data` | Subscribe | `std_msgs/String` | JSON object containing either sensor/analysis key-value pairs **or** an image packet `{"type": "soil" \| "rock" \| "field", "image": "<base64>"}` |

### All 22 Expected Data Keys (`data_store`)
- **GPS / Location (4):** `latitude`, `longitude`, `elevation`, `accuracy`
- **Atmosphere (4):** `pressure`, `temperature`, `humidity`, `air_quality`
- **Soil (4):** `soil_moisture`, `subsurface_temp`, `soil_type`, `soil_texture`
- **Rock (3):** `rock_type`, `rock_char`, `rock_comp`
- **Spectroscopy (3):** `wavelength`, `absorbance`, `transmittance`
- **Stratigraphy (4):** `strata_texture`, `water_retention`, `environment`, `water_history`

### All 3 Expected Image Slots (`image_slots`)
- `"field"` → saved as `site1.png`
- `"soil"` → saved as `soil.png`
- `"rock"` → saved as `rock.png`

---

## 🚀 How to Run

```powershell
# Option A: Standalone sample PDF (no ROS 2 needed)
pip install pymupdf pillow
python NORMAL_REPORT_GENERATION.py

# Option B: ROS 2 workstation subscriber node (inside sourced ROS 2 env)
python ROS_REPORT_GENERATION.py
# Then type 'c' and press Enter to publish /approve and wait for Jetson/Rover packets.
```

---

## 🚨 Code Notes & Improvement Ideas

- **In `NORMAL_REPORT_GENERATION.py`:** `data` defines `"strata_texture"` and `"water_retention"` twice and includes `"formation"` (unused — line `132` prints `data['environment']`). Also note `y` coordinates for GPS (`180–225`) overlap slightly with `site1.png` (`110–240`) if `site1.png` exists — shifting GPS text down fixes the overlap.
- **In `ROS_REPORT_GENERATION.py`:** `ready_for_pdf()` waits for all **22** keys (including spectroscopy & stratigraphy), yet `generate_pdf()` currently only draws Location, Atmosphere, Soil, and Rock sections (copying the extra `insert_text` blocks from `NORMAL_REPORT_GENERATION.py` adds those two sections right in!).
- **Missing images guard:** `ROS_REPORT_GENERATION.py` checks `os.path.exists("logo.png")` before inserting the optional logo.
