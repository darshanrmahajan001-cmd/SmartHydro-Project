<div align="center">

# 🌱 SmartHydro

### A hydroponic farm that waters itself

IoT-based smart hydroponic system with automatic water circulation, built by **Group 18 · Sanjivani University**

[![Live website](https://img.shields.io/badge/🌐_Live_website-open-1f9d55?style=for-the-badge)](https://darshanrmahajan001-cmd.github.io/SmartHydro-Project/)
[![Poster PDF](https://img.shields.io/badge/📄_A1_poster-download-0ea5e9?style=for-the-badge)](poster/SmartHydro_Poster_A1.pdf)
[![Demo video](https://img.shields.io/badge/▶_Demo_video-18_s-f59e0b?style=for-the-badge)](assets/video/smarthydro_working_demo.mp4)

![ESP32](https://img.shields.io/badge/ESP32-IoT-E7352C?logo=espressif&logoColor=white)
![SolidWorks](https://img.shields.io/badge/CAD-SolidWorks-DA291C)
![Plants](https://img.shields.io/badge/plants-20-1f9d55)
![Cost](https://img.shields.io/badge/cost-₹5,900-6b7280)

<a href="poster/SmartHydro_Poster_A1.pdf"><img src="poster/SmartHydro_Poster_preview.png" alt="SmartHydro A1 project poster" width="620"></a>

<sub>Click the poster to open the PDF · <a href="poster/smarthydro-poster.html">editable source</a></sub>

</div>

---

## 🚀 Start here

| I want to… | Go to |
| :--- | :--- |
| See the project in 2 minutes | [**Website**](https://darshanrmahajan001-cmd.github.io/SmartHydro-Project/) |
| Watch it working | [Demo video (18 s)](https://darshanrmahajan001-cmd.github.io/SmartHydro-Project/#home) · [MP4 file](assets/video/smarthydro_working_demo.mp4) |
| Play with the pump logic | [Interactive simulator](https://darshanrmahajan001-cmd.github.io/SmartHydro-Project/#simulator) |
| Spin the 3D model | [3D viewer](https://darshanrmahajan001-cmd.github.io/SmartHydro-Project/viewer3d.html) |
| Print the poster | [A1 poster PDF](poster/SmartHydro_Poster_A1.pdf) |
| Browse all 80 photos | [Photo gallery](https://darshanrmahajan001-cmd.github.io/SmartHydro-Project/#gallery) |
| Read the electronics details | [docs/electronics.md](docs/electronics.md) |
| See the original detailed site | [Classic version](https://darshanrmahajan001-cmd.github.io/SmartHydro-Project/classic.html) |

## 📊 At a glance

| | |
| :--- | :--- |
| **What it does** | Grows plants without soil and switches the water pump on/off by itself |
| **Frame** | 4 × 4 × 2 ft welded mild-steel square pipe |
| **Grow channels** | 4 × 3-inch PVC pipes in a front/back zigzag, 9 in apart |
| **Capacity** | 20 plants (5 net cups per pipe) |
| **Brain** | ESP32 + 5 V relay |
| **Sensors** | Moisture (GPIO 34), DS18B20 temperature (GPIO 4), HW-038 water level (GPIO 35) |
| **Pump** | Submersible pump switched by the relay on GPIO 26 |
| **Total cost** | ₹5,900 |

## 💧 How it works

```mermaid
flowchart LR
    A["🌡️ Sense<br/>moisture · level · temp"] --> B{"🧠 ESP32 decides"}
    B -- "dry & tank OK" --> C["⚡ Relay ON<br/>(GPIO 26)"]
    B -- "wet enough or tank low" --> D["⏸️ Pump OFF"]
    C --> E["💦 Pump lifts solution<br/>to Pipe 1"]
    E --> F["⬇️ Flows down<br/>Pipe 1 → 2 → 3 → 4"]
    F --> G["🪣 Drains back<br/>to the reservoir"]
    G --> A
    D --> A
```

| Situation | What the ESP32 does |
| :--- | :--- |
| Root zone is dry **and** the reservoir has water | Relay ON → pump runs |
| Root zone is wet enough | Relay OFF → roots get air |
| Reservoir water level is low | Pump is locked OFF (dry-run guard) |
| Temperature | Monitored and reported; it doesn't switch the pump |

> 🎮 The [simulator on the website](https://darshanrmahajan001-cmd.github.io/SmartHydro-Project/#simulator) lets you move a moisture slider and watch these rules work. It uses example thresholds (ON at 40 %, OFF at 65 %), not live data from the rig.

## 🔧 Build journey

<table>
<tr><td align="center" width="33%"><img src="assets/images/workshop_cutting_frame.jpg" width="240"><br><sub><b>1 · Cut the steel</b></sub></td><td align="center" width="33%"><img src="assets/images/workshop_welding_frame.jpg" width="240"><br><sub><b>2 · Weld the frame</b></sub></td><td align="center" width="33%"><img src="assets/images/workshop_welding_brackets.jpg" width="240"><br><sub><b>3 · Pipe brackets</b></sub></td></tr>
<tr><td align="center" width="33%"><img src="assets/images/workshop_marking_pvc_pipes.jpg" width="240"><br><sub><b>4 · Mark the pipes</b></sub></td><td align="center" width="33%"><img src="assets/images/workshop_cutting_pvc_slots.jpg" width="240"><br><sub><b>5 · Cut cup holes</b></sub></td><td align="center" width="33%"><img src="assets/images/workshop_polishing_frame.jpg" width="240"><br><sub><b>6 · Grind & polish</b></sub></td></tr>
<tr><td align="center" width="33%"><img src="assets/images/workshop_painting_frame.jpg" width="240"><br><sub><b>7 · Paint</b></sub></td><td align="center" width="33%"><img src="assets/images/workshop_frame_pipes_structure.jpg" width="240"><br><sub><b>8 · Fit pipes</b></sub></td><td align="center" width="33%"><img src="assets/images/workshop_full_rig_assembled.jpg" width="240"><br><sub><b>9 · Working rig</b></sub></td></tr>
</table>

## ⚡ Electronics

| Part | Job | ESP32 pin |
| :--- | :--- | :--- |
| ESP32 dev board | Reads sensors, runs the logic | — |
| 1-channel 5 V relay | Switches the pump | GPIO 26 (output) |
| Soil moisture sensor | Root-zone wetness in Pipe 1 | GPIO 34 (analog) |
| DS18B20 waterproof probe | Solution temperature | GPIO 4 (1-Wire) |
| HW-038 water level sensor | Reservoir level / dry-run guard | GPIO 35 (analog) |
| Submersible pump | Lifts solution to Pipe 1 | Via relay contacts |

More photos and details: [docs/electronics.md](docs/electronics.md)

## 💰 Cost

| # | Item | Qty | Cost (₹) |
| :-: | :--- | :-: | --: |
| 8 | Relay module | 1 | 100 |
| 9 | PVC pipe / hydroponic channel | 1 set | 500 |
| 10 | Water tank / reservoir | 1 | 250 |
| 11 | Plant net pots | 6 | 120 |
| 12 | Nutrient solution | 1 set | 250 |
| 13 | Growing medium (cocopeat) | 1 pack | 100 |
| 14 | Connecting & jumper wires | 1 set | 150 |
| 15 | Power supply (12 V) | 1 | 250 |
| 16 | Pipe connectors & tubing | 1 set | 150 |
| 17 | Breadboard | 1 | 100 |
| 1–7, 18 | ESP32, sensors, pump and frame/base structure | — | 3,930 |
| | **Total** | | **5,900** |

<sub>Items 1–7 and 18 are shown as one combined amount until the separate prices are added.</sub>

## 🛠️ Other makerspace work

| | |
| :--- | :--- |
| 🖨️ **3D printing** (Bambu Lab A1 / P1S) | [docs/3d-printing.md](docs/3d-printing.md) |
| 🔬 **Laser cutting** (SIL CO₂ laser, 1200 × 900 mm bed) | [docs/laser-cutting.md](docs/laser-cutting.md) |

## 📁 What's in this repo

```text
SmartHydro-Project/
├── index.html          ← the website (interactive)
├── classic.html        ← the original detailed website
├── viewer3d.html       ← standalone 3D model viewer
├── poster/             ← A1 poster: PDF, preview images, editable HTML
├── docs/               ← electronics, 3D printing and laser cutting notes
└── assets/
    ├── images/         ← full-size photos (workshop, CAD, electronics, ...)
    ├── thumbs/         ← small copies used by the website for fast loading
    └── video/          ← working demo video
```

## 💻 Run it on your computer

```bash
git clone https://github.com/darshanrmahajan001-cmd/SmartHydro-Project.git
cd SmartHydro-Project
python -m http.server 8080
```

Then open <http://localhost:8080>.

## 👥 Team

**Group 18 · Department of Mechanical Engineering & Makerspace, Sanjivani University**

| Omkar Chaudhary | Sarthak Boste | Darshan Mahajan | Rushikesh Sonawane |
| :-: | :-: | :-: | :-: |

**Guide:** Dr. Kiran Wakchaure

Original website by [Omkar Chaudhary](https://omkarchaudhary10.github.io/SmartHydro/) · redesign, poster and repo by Darshan Mahajan.

<details>
<summary><b>📸 Photo log (30 photos) - click to open</b></summary>

<table>
<tr><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.00_AM.jpeg" width="260"><br><sub>Completed rig on site, Sanjivani campus</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.02_AM.jpeg" width="260"><br><sub>Team with the finished prototype</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.03_AM.jpeg" width="260"><br><sub>Rig with net cups, supply and drain hoses</sub></td></tr>
<tr><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.05_AM.jpeg" width="260"><br><sub>SolidWorks: Hydro_Net_Cup</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.07_AM.jpeg" width="260"><br><sub>Cut net cups</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.09_AM.jpeg" width="260"><br><sub>Frame with slotted PVC pipes</sub></td></tr>
<tr><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.10_AM.jpeg" width="260"><br><sub>Frame and pipes, side view</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.12_AM.jpeg" width="260"><br><sub>Frame and pipes with reservoir</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.19_AM.jpeg" width="260"><br><sub>Cutting MS square pipe on the chop saw</sub></td></tr>
<tr><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.20_AM.jpeg" width="260"><br><sub>Chop-saw cutting</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.22_AM.jpeg" width="260"><br><sub>Chop-saw cutting</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.23_AM.jpeg" width="260"><br><sub>Chop-saw cutting</sub></td></tr>
<tr><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.25_AM.jpeg" width="260"><br><sub>Arc welding pipe brackets</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.26_AM.jpeg" width="260"><br><sub>Welding brackets</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.28_AM.jpeg" width="260"><br><sub>SolidWorks: final assembly (Assem2)</sub></td></tr>
<tr><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.29_AM.jpeg" width="260"><br><sub>Welding brackets</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.30_AM.jpeg" width="260"><br><sub>Welding the base frame</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.31_AM.jpeg" width="260"><br><sub>SolidWorks: elbow fitting (12)</sub></td></tr>
<tr><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.32_AM.jpeg" width="260"><br><sub>SolidWorks: slotted PVC pipe</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.34_AM.jpeg" width="260"><br><sub>SolidWorks: hydroponic system stand</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.35_AM.jpeg" width="260"><br><sub>SolidWorks: pipe end cap (pipe buttom)</sub></td></tr>
<tr><td align="center"><img src="assets/images/project_photos/2026-11-27_10.33.36_AM.jpeg" width="260"><br><sub>SolidWorks: cup 2</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.35.17_AM.jpeg" width="260"><br><sub>SolidWorks: riser_pipe_L1_supply</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.35.18_AM.jpeg" width="260"><br><sub>SolidWorks: pipe .o2 (drain hose)</sub></td></tr>
<tr><td align="center"><img src="assets/images/project_photos/2026-11-27_10.35.21_AM.jpeg" width="260"><br><sub>SolidWorks: ESP32_Soil_Moisture_Assembly</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.35.22_AM.jpeg" width="260"><br><sub>SolidWorks: submersible_pump</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.35.23_AM.jpeg" width="260"><br><sub>SolidWorks: Pump_Power_Cable</sub></td></tr>
<tr><td align="center"><img src="assets/images/project_photos/2026-11-27_10.35.25_AM.jpeg" width="260"><br><sub>SolidWorks: DS18B20_Temperature_Probe</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.35.34_AM.jpeg" width="260"><br><sub>SolidWorks: Jumper_Wire_FF_Straight_Signal</sub></td><td align="center"><img src="assets/images/project_photos/2026-11-27_10.35.34_AM_b.jpeg" width="260"><br><sub>HW-038 water level sensor</sub></td></tr>
</table>

</details>

---

<sub>© 2026 SmartHydro · Group 18 · Sanjivani University · MIT License · for academic and educational use.</sub>
