# 🛰️ GeoRoadAI — Satellite Road Extraction & Temporal Change Detection System

A geospatial AI platform to extract road networks (including $\ge 6.1\text{m}$ / 20-foot corridors), vectorize centerlines into GIS formats, detect temporal road changes across bitemporal satellite imagery, and deliver automated PDF/email analysis reports.

---

## ⚡ Quick Start

### 1. Clone the Repository & Install Dependencies
```bash
git clone https://github.com/Vidhi2005-hub/Satellite-road-detection-system.git
cd Satellite-road-detection-system
python -m pip install -r requirements.txt
```
*(Requires Python 3.10+. If you have multiple Python versions installed on Windows, ensure `python` matches the interpreter where you installed `requirements.txt`.)*

### 2. Launch the Unified Web Platform
On Windows, double-click `run.bat` in **File Explorer**, or run from your terminal inside the repository root:
```powershell
python server.py
```
This starts the Flask server at **`http://localhost:8080`** and opens the interface in your default browser:
- **`/` (`intro.html`)**: Landing screen with navigation to all three modules.
- **`/workspace` (`index.html`)**: Single-scene 4-stage road extraction (upload `.png`, `.jpg`, `.tif`, `.tiff`, `.jp2`).
- **`/temporal` (`temporal.html`)**: 8-stage bitemporal road change detection (pre-loaded Sentinel-2/OSCD `test_000`–`test_017` samples or custom before/after uploads).
- **`/email` (`email.html`)**: Email & PDF report delivery portal (defaults to `mock` provider; configurable for SMTP/Resend via `SIH-1/.env` or the UI).

> **Note on Model Weights (`weights/best_road_seg_unet.pth`):**
> The web platform (`/workspace` via `run_user_image.py` and `/temporal` via `module_3` adaptive geospatial segmentation) runs out of the box without a `.pth` checkpoint. If you use the PyTorch U-Net CLI (`main.py extract` / `main.py change`) or `restore_exact_heatmap.py`, place your trained checkpoint at `weights/best_road_seg_unet.pth`.

---

## 🔄 Project Workflow

1. **Single-Scene Road Extraction (`/workspace` & `run_user_image.py`)**
   - **Stage 1 — Preprocessing**: Multi-scale LAB CLAHE contrast enhancement and sharpening.
   - **Stage 2 — Road Probability Heatmap**: Multi-scale Frangi curvilinear ridge filtering fused with multi-angle directional line responses and water-body suppression.
   - **Stage 3 — Topology & Centerlines**: Elongated component filtering and morphological skeletonization (`1 px` centerlines).
   - **Stage 4 — Vector Overlay & Export**: Crisp red centerline overlay, 4-panel composite image, and GeoJSON vector export.

2. **Bitemporal Road Change Detection (`/temporal` & `module_3/het project`)**
   - Runs an 8-stage geospatial pipeline (`georoadai.pipeline.run_georoad_analysis`):
     1. Raster metadata & Ground Sample Distance (GSD) calculation
     2. Bitemporal compatibility scoring
     3. Footprint intersection & Common Analysis Grid reprojection
     4. Photogrammetric co-registration & RMSE check
     5. Cloud/shadow/canopy occlusion masking
     6. Tiled road segmentation & probability extraction
     7. Euclidean distance-transform road width estimation & GIS vectorization
     8. Road network comparison (`NEW_ROAD`, `ROAD_WIDENING`, `REMOVED_ROAD`, `UNCHANGED`) & HTML/GPKG report generation

3. **Production GeoTIFF CLI (`main.py` & `src/`)**
   - Streaming windowed I/O via `rasterio` for large GeoTIFFs, overlap-aware Gaussian blending, distance-transform width filtering ($\ge 6.096\text{m}$), and spatial change matching.

4. **Report & Email Service (`SIH-1/email_service`)**
   - Generates PDF analysis reports via ReportLab and delivers them using `MockEmailProvider`, `SMTP`, or `Resend`.

---

## 💻 CLI Usage Guide

### 1. Inspect Satellite GeoTIFF Metadata & GSD
```powershell
python main.py inspect --input sample_satellite_t1.tif
```

### 2. Extract Road Network ($\ge 6.1\text{m}$ / 20ft) *(requires `weights/best_road_seg_unet.pth`)*
```powershell
python main.py extract `
  --input sample_satellite_t1.tif `
  --checkpoint weights/best_road_seg_unet.pth `
  --output outputs/t1_extraction/ `
  --min-width 6.096 `
  --threshold 0.35
```

### 3. Temporal Road Change Detection *(requires `weights/best_road_seg_unet.pth`)*
```powershell
python main.py change `
  --before sample_satellite_t1.tif `
  --after sample_satellite_t2.tif `
  --checkpoint weights/best_road_seg_unet.pth `
  --output outputs/temporal_changes/ `
  --min-change-length 20.0
```

### 4. Standalone Exact Heatmap Script *(requires `weights/best_road_seg_unet.pth`)*
```powershell
python restore_exact_heatmap.py "path/to/your_image.png" "City Name"
```

---

## 📂 Generated Output Files

| Workflow | Output Location | Generated Files & Purpose |
| :--- | :--- | :--- |
| **Web Road Extraction** (`/workspace`) | `results/` | `<run_id>_stage1_preprocessed.png` (input RGB), `<run_id>_stage2_heatmap.png` (inferno probability map), `<run_id>_stage3_topology.png` (cyan centerline graph), `<run_id>_stage4_final_overlay.png` (red road vectors over satellite image), `<run_id>_4panel_output.png` (300 DPI 4-panel sheet), `<run_id>_roads.geojson` (vector LineStrings). |
| **Temporal Change Detection** (`/temporal`) | `module3_upload_results/<run_id>/results/` | `alignment/` (`aligned_before.jpg`, `aligned_after.jpg`, `registration.json`), `quality/` (`cloud_*.jpg`, `shadow_*.jpg`), `segmentation/` (`*_mask.jpg`, `*_probability.jpg`), `roads/` (`before_roads.gpkg`, `after_roads.gpkg`), `change/` (`road_changes.gpkg`, `change_mask.jpg`), `statistics/summary.json`, `report/report.html`. |
| **CLI Extraction** (`main.py extract`) | `outputs/t1_extraction/` | `road_probability.tif` (continuous float probability GeoTIFF), `road_mask.tif` (cleaned binary mask GeoTIFF), `roads.gpkg` (OGC GeoPackage), `roads.geojson` (WGS84 GeoJSON), `road_extraction_summary.png` (4-panel diagnostic figure). |
| **CLI Change Detection** (`main.py change`) | `outputs/temporal_changes/changes/` | `new_roads.gpkg` & `.geojson`, `removed_roads.gpkg` & `.geojson`, `all_changes.gpkg` & `.geojson`. |
| **Heatmap Script** (`restore_exact_heatmap.py`) | `results/` | `<city_name>_exact_4panel.png` (4-panel diagnostic sheet) and `<city_name>_exact_overlay.png` (red road overlay). |

---

## 🧪 Running Unit Tests

Run the core pipeline unit tests from the repository root:
```powershell
python -m unittest tests/test_width.py tests/test_tiling.py tests/test_blending.py tests/test_change_detection.py tests/test_metadata.py
```

Run the email service unit tests:
```powershell
cd SIH-1
python test_email_service.py
```

---

## 🛠️ Troubleshooting

- **`ModuleNotFoundError: No module named 'flask'` (or `rasterio`, `geopandas`, `skimage`, etc.)**
  Install all dependencies into the same Python interpreter that runs `server.py`:
  ```powershell
  python -m pip install -r requirements.txt
  ```
  On Windows, if you have multiple Python versions installed (check with `py -0p`), make sure `python --version` matches the environment where packages were installed.

- **Clicking `run.bat` opens it in VS Code instead of running it**
  Clicking a `.bat` file in the VS Code/IDE file tree opens it in the editor. Either run `.\run.bat` (or `python server.py`) in the integrated terminal, or right-click `run.bat` → **Reveal in File Explorer** and double-click it there.

- **`.\run.bat : The term '.\run.bat' is not recognized...`**
  Your terminal is not inside the project folder. `cd` into the repository directory first:
  ```powershell
  cd path\to\Satellite-road-detection-system
  .\run.bat
  ```

- **`FileNotFoundError: Model weights not found at weights/best_road_seg_unet.pth`**
  This checkpoint is excluded from Git due to file size. Download/place your `.pth` weights at `weights/best_road_seg_unet.pth` before running `main.py extract`, `main.py change`, or `restore_exact_heatmap.py`. The web platform (`python server.py`) works without it.

- **`git status` reports `fatal: not a git repository`**
  This happens if you downloaded the project as a `.zip` archive (`-main`) instead of cloning it. Use `git clone https://github.com/Vidhi2005-hub/Satellite-road-detection-system.git` to keep `.git` history intact.

---

## 📁 Repository Structure

```text
.
├── config.yaml                 # Master pipeline configuration
├── configs/default.yaml        # Detailed CLI pipeline parameters
├── main.py                     # CLI entry point (inspect, extract, change)
├── server.py                   # Unified Flask backend & frontend server (port 8080)
├── run.bat                     # Windows launcher for server.py
├── run_user_image.py           # 4-stage road extraction engine used by /api/process
├── restore_exact_heatmap.py    # Standalone U-Net + curvilinear heatmap script
├── requirements.txt            # Python dependencies
├── intro.html / index.html     # Landing page & Road Extraction UI
├── temporal.html / email.html  # Temporal Change Detection & Email System UIs
├── src/                        # Modular GeoTIFF streaming, tiling, blending, vectorization & CLI
├── module_3/het project/       # 8-stage bitemporal change detection package (georoadai)
├── SIH-1/                      # Modular email & PDF report delivery service
├── tests/                      # Core unit tests (width, tiling, blending, change detection, metadata)
└── weights/                    # Place best_road_seg_unet.pth here for U-Net CLI runs
```