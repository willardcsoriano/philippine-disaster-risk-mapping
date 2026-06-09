# Philippine Disaster Risk Mapping

## Overview

An AI-augmented disaster prioritization study covering 879 barangays across 12 Philippine cities. The analysis combines Project NOAH flood and landslide hazard data, WorldPop population estimates, and Google Open Buildings counts into a composite exposure score that surfaces the highest-priority barangays for disaster risk reduction investment. The methodology — implemented as a single Jupyter notebook — was authored on Google Colab with a T4 GPU; this repository documents both the Colab and local execution paths. The pretrained computer vision benchmark (SAM ViT-Huge) is GPU-bound, so most local machines should run the tabular analysis locally and offload the vision cells to Colab. All data is sourced from Project CCHAIN (Thinking Machines Data Science, 2024).

## Table of Contents

- [Overview](#overview)
- [Running the notebook](#running-the-notebook)
  - [Option A — Colab (recommended for the full run)](#option-a-colab-recommended-for-the-full-run)
  - [Option B — Local (VS Code or Jupyter)](#option-b-local-vs-code-or-jupyter)
- [What runs locally without a GPU](#what-runs-locally-without-a-gpu)
- [Minimum specs to run end-to-end locally](#minimum-specs-to-run-end-to-end-locally)
- [Repository layout](#repository-layout)
- [Data sources](#data-sources)
  - [License](#license)
- [Authors](#authors)

## Running the notebook

The notebook auto-detects its environment. On Colab it mounts Google Drive; locally it uses paths inside this repository. Pick the path that matches your hardware.

### Option A — Colab (recommended for the full run)

[Open in Colab](https://colab.research.google.com/drive/1oHcCQodJH8FKt5zlRURmOWn69-CCxeva?usp=sharing)

Runs end-to-end in ~10–15 minutes. Before running, set the runtime to a T4 GPU: **Runtime → Change runtime type → T4 GPU**. Mounts Drive at `/content/drive/MyDrive/disaster_risk_mapping/` for `data/` and `outputs/`. No local setup required.

**Syncing Colab outputs back to this repo.** After the notebook finishes on Colab, two artifacts need to come back:

1. **The executed notebook** (with inline figures embedded so GitHub renders them): in Colab, **File → Download → .ipynb**, then replace `notebook/philippine_disaster_risk_mapping.ipynb` locally and commit.
2. **The standalone output files** (CV detection PNGs, charts, CSVs): run the last code cell — **Section 15: Bundle Outputs for Local Sync** — to zip `outputs/` and trigger a browser download. Unzip the archive into the local `outputs/` directory and commit the new files.

### Option B — Local (VS Code or Jupyter)

> **Hardware requirement:** The tabular analysis (cells 0–16, 27–37) runs on any modern machine with 4 GB RAM. The full notebook requires at least **16 GB RAM** for the YOLO and SAM ViT-Base cells, and a **GPU with 8 GB VRAM** (e.g. RTX 3060, T4) for SAM ViT-Huge. If your machine falls short, use Option A — all committed outputs in `outputs/` were generated on Colab and are already in this repo.

When run locally, data and outputs land in this repo:

```
data/      raw CSVs downloaded from HDX (already committed)
outputs/   generated maps, charts, CSVs, and CV overlays (already committed)
```

**Setup:**

```bash
python3 -m venv .venv
.venv/bin/pip install pandas numpy matplotlib pillow \
    geopandas folium shapely contextily pyproj \
    torch ultralytics transformers huggingface_hub
```

Open `notebook/philippine_disaster_risk_mapping.ipynb` in VS Code, select the `.venv` kernel, then **Run All**.

## What runs locally without a GPU

| Cells | Workload | CPU-only behaviour |
|---|---|---|
| 0–16 | Data load, joins, hazard scoring, ranking, folium map | seconds to minutes |
| 17 | YOLOv8m building detection on top-3 barangays | ~5–15 s per tile |
| 24 M1–M3 | YOLO + SAM ViT-Base benchmark | ~1–3 min per tile |
| **24 M4 + 26** | **SAM ViT-Huge (~2.5 GB)** | **GPU effectively required** — OOMs on <16 GB RAM, 20+ min per tile on weak CPUs |
| 27–37 | Google Open Buildings join, composite exposure, findings, recommendations | seconds |

For local-only execution, either skip the SAM ViT-Huge blocks (cells 24 M4 and 26) or generate those overlays on Colab and drop the resulting PNGs into `outputs/`. The headline numbers in the analysis come from the Google Open Buildings join (cell 29 onward), not from SAM — the pretrained-CV benchmark is a methodology demonstration.

## Minimum specs to run end-to-end locally

| Tier | CPU | RAM | GPU |
|---|---|---|---|
| Tabular analysis only | any modern x86_64 | 4 GB | none |
| Full notebook minus SAM ViT-Huge | 6+ cores | 16 GB | none |
| Full notebook, smooth | 6+ cores | 16 GB | NVIDIA, 8 GB VRAM (RTX 3060/4060, T4, A2000 class) |

If your machine is below the middle tier, Option A (Colab) is the correct path.

## Repository layout

```
notebook/philippine_disaster_risk_mapping.ipynb   the analysis
data/                                             raw CCHAIN CSVs
outputs/
  philippine_disaster_risk_mapping.pdf            full notebook export
  maps/                                           folium risk map (HTML + PNG)
  charts/                                         summary visualizations
  data/                                           ranked CSVs and findings tables
  cv/                                             building detection and SAM overlays
.venv/                                            local Python environment   (gitignored)
```

## Data sources

The five CSVs used by the notebook are committed under `data/` for reproducibility. They were retrieved from Project CCHAIN — Thinking Machines Data Science, Lacuna Fund, 2024 — published on HDX: <https://data.humdata.org/dataset/project-cchain>. The data covers 2003-01-01 to 2024-03-31; the HDX dataset record was last modified 2025-04-15. Cell 2 of the notebook also re-downloads anything missing from the canonical source on demand.

- `project_noah_hazards.csv` — flood and landslide hazard percentages (UP Resilience Institute / DOST Project NOAH)
- `worldpop_population.csv` — WorldPop population estimates
- `brgy_geography.csv` — barangay boundaries, area, coastal status
- `location.csv` — PSGC administrative hierarchy
- `google_open_buildings.csv` — pre-aggregated building counts per barangay (Google Open Buildings via CCHAIN)

Full dataset documentation: <https://thinkingmachines.github.io/project-cchain/>.

### License

Project CCHAIN is licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)** — <https://creativecommons.org/licenses/by/4.0/>. The CSVs in `data/` are redistributed unmodified under that license, with attribution to Thinking Machines Data Science and Lacuna Fund as required. Project CCHAIN contains one ODbL-licensed table (`tm_open_buildings.csv`); that file is **not** used by this notebook and is **not** included in `data/`.

## Authors

Champagne Sheng Gonzales, Dylan Hope Salazar, and Willard Soriano. Produced in fulfillment of coursework for the AI4 program, June 2026.
