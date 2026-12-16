<div align="center">

# FSEC 2026 · Hefei Luogang Park (`v6.6 Slalom 16`)

**Assetto Corsa Track Mod · Autocross & Endurance Layouts with 16 m Slaloms & Blue-Flag Passing Zones**

[![Release](https://img.shields.io/github/v/release/hahaNewman/FSEC-Luogang-2026-AC?label=Latest%20Release&color=00B894)](https://github.com/hahaNewman/FSEC-Luogang-2026-AC/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Assetto Corsa](https://img.shields.io/badge/Assetto%20Corsa-CSP%20Track%20Scripts-orange.svg)](#installation)

<p>
  <a href="https://github.com/hahaNewman/FSEC-Luogang-2026-AC/releases/download/v6.6-Slalom16/FSEC_Luogang_2026_v6_6_Slalom16_CM.zip">Download Track Pack</a> •
  <a href="#track-layouts--features">Layouts & Features</a> •
  <a href="#16-m-slaloms--ai-verification">Slaloms & AI</a> •
  <a href="#field-survey--gallery">Gallery</a> •
  <a href="#installation">Installation</a> •
  <a href="https://github.com/hahaNewman/FSEC-E18X-Ultra-AC">Paired E18X Ultra Car Repo</a>
</p>

<img src="assets/images/track_endurance.png" alt="FSEC 2026 Hefei Luogang Endurance Preview" width="92%" />

</div>

---

## Download

Because the full Content Manager track package exceeds GitHub's 100 MB single-file Git push limit, the complete archive is hosted in **[GitHub Releases](https://github.com/hahaNewman/FSEC-Luogang-2026-AC/releases/latest)**:

| Track Pack | Filename | Version | Track Folder ID | Size | Download |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **FSEC 2026 Hefei Luogang** | `FSEC_Luogang_2026_v6_6_Slalom16_CM.zip` | `v6.6 Slalom 16` | `fsec_luogang_2026_v6_6` | ~238.6 MB | [Direct ZIP Download](https://github.com/hahaNewman/FSEC-Luogang-2026-AC/releases/download/v6.6-Slalom16/FSEC_Luogang_2026_v6_6_Slalom16_CM.zip) |

> **Paired Car Mod**: Recommended to test alongside our separate open-source car repository **[UNNC Speeduck · E18X Vespera Ultra (`0.10.7X-Ultra`)](https://github.com/hahaNewman/FSEC-E18X-Ultra-AC)**.

---

## Track Layouts & Features

**`fsec_luogang_2026_v6_6`** reconstructs the 2026 Formula Student Electric China (FSEC) circuit at Hefei Luogang Park using on-site GPS walk traces and team-marked racing lines. It includes **Autocross** and **Endurance** layouts, each supporting **8 grid slots and 8 pit boxes**.

<div align="center">
  <img src="assets/images/track_autocross.png" alt="Autocross Preview" width="49%" />
  <img src="assets/images/track_endurance.png" alt="Endurance Preview" width="49%" />
</div>

### Key Specifications

| Parameter | Details |
| :--- | :--- |
| **Location / Coordinates** | Hefei Luogang Park, China (`31.7754984, 117.3048027`) |
| **Direction / Width** | Counter-clockwise · `~4.5 m` |
| **Reference / AI Spline Length** | `1,055.0 m` reference line · `1,041.5 m` optimized AI spline |
| **Grid / Pit Capacity** | **8 grid slots + 8 pit boxes** on both layouts |
| **Slalom Configuration** | Three open 16 m slalom zones (`4 + 5 + 4` yellow cones, visual-only / non-collidable) |

### Layout Modes

- **Autocross**: Flying-lap layout featuring first-run and second-run access loops.
- **Endurance**: Adds the driver-change loop and **3 left-side blue-flag passing lanes** with CSP scripting for dynamic AI yield guidance, `CLEAR` detection, and a minimum `2.1 s` safe-merge check against approaching traffic.

<div align="center">
  <img src="assets/images/layout_autocross.png" alt="Autocross Schematic" width="49%" />
  <img src="assets/images/layout_endurance.png" alt="Endurance Schematic" width="49%" />
</div>

---

## 16 m Slaloms & AI Verification

- **16 m Slalom Geometry**: Enter from either side of the first yellow cone and alternate cleanly; entry/exit distances are measured along the slalom axis to the bounding gate midpoints:
  - **Slalom 01 (Outbound)**: 4 yellow cones, `16 m` spacing, entry `11.57 m` / exit `11.42 m`
  - **Slalom 02 (Outbound)**: 5 yellow cones, `16 m` spacing, entry `23.89 m` / exit `23.89 m`
  - **Slalom 03 (Return)**: 4 yellow cones, `16 m` spacing, entry `27.13 m` / exit `27.13 m`
- **Exported Engineering Data**: Each layout's `ui/` folder includes `cones.csv`, `centerline.csv`, `ai_line.csv` (with offline DRe24 target speeds), and `clearances.csv` (barrier clearances).
- **CSP Log Speed Verification**: After an AI lap, search `LG66_S16` in `Documents\Assetto Corsa\logs\custom_shaders_patch.log` to inspect per-sector `min_kmh`, `avg_kmh`, and `max_kmh` (DRe24 dry slalom target speed is `~54 km/h`).

<div align="center">
  <img src="assets/images/track_slalom_analysis.png" alt="Slalom 16 and AI Line Analysis" width="94%" />
  <br /><br />
  <img src="assets/images/track_base_map.png" alt="Track Annotation Base Map" width="94%" />
</div>

---

## Field Survey & Gallery

<div align="center">
  <img src="assets/images/track_gps_walk.jpg" alt="GPS Walk Record at Luogang Park" width="38%" />
  &nbsp;&nbsp;
  <img src="assets/images/team_luogang_2026.jpg" alt="UNNC Speeduck at FSEC 2026" width="56%" />
  <p><em>Left: 1.05 km on-site GPS walk trace at Hefei Luogang Park · Right: UNNC Speeduck team at FSEC 2026</em></p>
</div>

---

## Installation

1. Download [`FSEC_Luogang_2026_v6_6_Slalom16_CM.zip`](https://github.com/hahaNewman/FSEC-Luogang-2026-AC/releases/download/v6.6-Slalom16/FSEC_Luogang_2026_v6_6_Slalom16_CM.zip) from **[GitHub Releases](https://github.com/hahaNewman/FSEC-Luogang-2026-AC/releases/latest)**.
2. **Install (choose one)**:
   - **Content Manager (Recommended)**: Drag and drop the `.zip` into Content Manager, search for `v6.6 Slalom 16`, and choose `Autocross` or `Endurance`.
   - **Manual**: Extract the `content/` folder inside the archive into your Assetto Corsa root directory.
3. **Compatibility**: `v6.6` uses its own standalone folder (`fsec_luogang_2026_v6_6`), does not conflict with `v6.5`, and **does not require Pace 1 patches**.
4. **CSP Settings**: Enable **CSP Track Scripts** and offline physics control to use dynamic AI guidance, blue-flag passing zones, and slalom timing.
5. Additional notes (Chinese) are available in [`docs/Track_Luogang_v6.6_Readme_CN.txt`](docs/Track_Luogang_v6.6_Readme_CN.txt).

---

## Repository Structure

```text
FSEC-Luogang-2026-AC/
├── assets/
│   └── images/                  # Track previews, schematics, slalom verification, GPS trace, and team photo
├── docs/
│   ├── Track_Luogang_v6.6_Readme_CN.txt  # Track installation & 16m slalom notes (Chinese)
│   ├── ui_track_autocross.json  # Autocross layout metadata
│   └── ui_track_endurance.json  # Endurance layout metadata
├── LICENSE                      # MIT License
└── README.md
```

---

## Credits & License

- **FSEC 2026 Luogang Layout Adaptation, 16 m Slaloms & AI/Track Scripting**: UNNC Speeduck / CDD'S STUDIO ([`hahaNewman`](https://github.com/hahaNewman))
- **Base Environment & Original Assets**: Base environment by **S.Victor** · Additional textures by **Studio 397** · Original AC base by **Berlin, Kimi and Pyplant / NRTFSAE**
- **License**: Documentation, configuration, and custom scripts in this repository are open-sourced under the [MIT License](LICENSE); base environment assets remain credited to their original authors.
