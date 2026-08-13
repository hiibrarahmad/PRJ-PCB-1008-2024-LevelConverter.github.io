<div align="center">

<img src="assets/LevelConverter-TOP.png" width="45%" alt="Level Converter — Top View"/>

# ⚡ PRJ-PCB-1008-2024-LevelConverter

### Bi-Directional 3.3V ↔ 5V Logic Level Converter

**Designed by [Ibrar Ahmad](https://github.com/hiibrarahmad)**

[![PCB Version](https://img.shields.io/badge/PCB%20Layers-2-00c8ff?style=for-the-badge)](#)
[![Channels](https://img.shields.io/badge/Channels-3%20Bi--Directional-22c55e?style=for-the-badge)](#)
[![Voltage](https://img.shields.io/badge/Voltage-1.8V%20%E2%80%93%205V-ff6b35?style=for-the-badge)](#)

[![Last Commit](https://img.shields.io/github/last-commit/hiibrarahmad/PRJ-PCB-1008-2024-LevelConverter.github.io?style=for-the-badge&color=0891b2&label=Last%20Commit)](../../commits/main)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-22c55e?style=for-the-badge&logo=github)](https://hiibrarahmad.github.io/PRJ-PCB-1008-2024-LevelConverter.github.io/)

</div>

---

## 📖 Project Overview

A compact **bi-directional logic level converter**, bridging the gap between 3.3V and 5V systems (also accommodating 2.8V and 1.8V devices). It steps 5V signals down to 3.3V and steps 3.3V signals up to 5V **simultaneously on the same channel** — each of the 3 channels uses a single N-channel MOSFET plus a pair of pull-up resistors, replicated three times across the board. Originally designed in Altium, April 2024.

**[🔍 View Interactive PCB/BOM Explorer →](https://hiibrarahmad.github.io/PRJ-PCB-1008-2024-LevelConverter.github.io/)**

---

## 🖼️ PCB Preview

<table>
<tr>
<td align="center" width="50%">

**🔝 Top Side**

<img src="assets/LevelConverter-TOP.png" width="100%" alt="Level Converter — Top View"/>

</td>
<td align="center" width="50%">

**🔻 Bottom Side**

<img src="assets/LevelConverter-BOT.png" width="100%" alt="Level Converter — Bottom View"/>

</td>
</tr>
</table>

---

## 🎯 Key Specifications

| Detail | Value |
|--------|-------|
| Channels | 3 bi-directional (Q1/Q2/Q3, each with a pull-up pair R1–R6) |
| Voltage range | 5V, 3.3V, 2.8V, 1.8V (any HV/LV pair) |
| PCB layers | 2 (Top + Bottom copper, 0.04mm each) |
| Dielectric | FR-4, 0.32mm |
| Total board thickness | 0.41mm |
| Low-voltage connector (J1) | LV1, LV2, LV3, LV (common), GND |
| High-voltage connector (J2) | HV1, HV2, HV3, HV (common), GND |

## 🔌 How to Use

- **High Voltage (HV)**: connect the high-voltage rail (e.g. 5V) to the `HV` pin on J2.
- **Low Voltage (LV)**: connect the low-voltage rail (e.g. 3.3V) to the `LV` pin on J1.
- **Ground (GND)**: common ground, present on both J1 and J2.
- Route each signal to be converted through the matching `LV1`/`LV2`/`LV3` (J1) and `HV1`/`HV2`/`HV3` (J2) pin pair — each pair is one independent bi-directional channel.

## 💡 Applications

- Safely connecting low-voltage devices to higher-voltage systems
- IoT devices needing secure logic-level conversion
- Any multi-voltage-domain prototyping setup

---

## 📁 Repository Structure

```
PRJ-PCB-1008-2024-LevelConverter.github.io/
│
├── assets/
│   ├── LevelConverter-TOP.png   ← Top view render
│   ├── LevelConverter-BOT.png   ← Bottom view render
│   └── LevelConverter.step      ← Real STEP-exported 3D model
│
├── index.html                    ← Interactive PCB/BOM viewer (InteractiveHtmlBom)
└── README.md                     ← This file
```

---

## 🔗 Links

| Resource | URL |
|----------|-----|
| 🌐 Interactive Viewer | [hiibrarahmad.github.io/PRJ-PCB-1008-2024-LevelConverter.github.io](https://hiibrarahmad.github.io/PRJ-PCB-1008-2024-LevelConverter.github.io/) |
| 👤 Designer | [github.com/hiibrarahmad](https://github.com/hiibrarahmad) |

---

<div align="center">

**PRJ-PCB-1008-2024-LevelConverter**

*Bi-Directional Logic Level Converter · Designed by Ibrar Ahmad*

© 2024 hiibrarahmad. All Rights Reserved.

</div>
