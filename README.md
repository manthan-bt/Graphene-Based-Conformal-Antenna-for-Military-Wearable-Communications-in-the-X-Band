# Graphene-Based Conformal Antenna for Military Wearable Communications in the X-Band

**Published:** IEEE ANTS 2025 — [ieeexplore.ieee.org/document/11429791](https://ieeexplore.ieee.org/document/11429791)

**Authors:** Hruthik T · Yashita Varsha K · Manya K J · Manthan B T
**Guide:** Prof. Suganthi J, Department of ECE, PES University
**Duration:** August 2024 – December 2025

---

## Abstract

This project proposes the design and simulation of a flexible **graphene-PDMS E-slot microstrip patch antenna** optimized for X-band (8–12 GHz) military wearable communication. The antenna was evaluated under progressive conformal bending (30°, 45°, 60°, 90°) using CST Microwave Studio and benchmarked against a conventional copper-FR4 baseline.

**Key results:**
- S11 below **−26.3 dB** at 90° bend
- Gain of **9.87 dBi** at 90° bend
- Radiation efficiency **> 95%** across all bending states
- VSWR of **1.1** — near-perfect impedance match
- Resonant frequency shift **< 6%** across all bending angles
- Outperformed copper-FR4 baseline which showed negative gain and beamwidth collapse under bending

---

## Antenna Specifications (Final Design)

| Parameter | Value |
|---|---|
| Conductor | Graphene (σ = 3×10⁶ S/m, 35 μm thick) |
| Substrate | PDMS (εᵣ = 2.8, tan δ = 0.02, h = 1 mm) |
| Patch size | 12 × 16 × 0.035 mm |
| Operating frequency | 10 GHz (X-band, 8–12 GHz) |
| Slot type | E-slot (5 slots per side, 2×0.6 mm each) |
| Feed | Inset microstrip feed (50 Ω) |
| Simulation tool | CST Microwave Studio (FIT solver) |


---

## Key Results

| Bending Angle | Resonant Freq (GHz) | S11 (dB) | VSWR | Gain (dBi) | Beamwidth (°) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 0° (flat) | ~10.7 | −21.8 | 1.19 | 7.65 | 79.3 |
| 30° | ~9.5 | −23.5 | 1.14 | 9.19 | 60.3 |
| 45° | ~11.0 | −24.1 | 1.13 | 9.26 | 59.2 |
| 60° | ~11.0 | −24.6 | 1.12 | 9.19 | 58.7 |
| 90° | ~10.7 | −26.3 | 1.10 | 9.87 | 61.5 |

---

## Design Evolution

### Phase 1 — Basic Microstrip Patch
Standard rectangular microstrip patch on copper/FR4 to establish baseline and verify transmission line model calculations at 10 GHz resonance.

### Phase 2 — Material Exploration
Systematically evaluated conductor-substrate combinations:
- **Conductors:** Copper, Gold, Graphene
- **Substrates:** FR4, Rogers Duroid 5880, PDMS
- **Finding:** Graphene-PDMS showed best bending stability and lowest dielectric loss at X-band

### Phase 3 — Slot Loading & Geometry Optimization
Explored E-slot, L-slot, S-slot, and C-slot geometries to improve bandwidth, impedance matching, and surface current uniformity. Final design: E-slot on Graphene-PDMS.

### Phase 4 — Conformal Bending Analysis
Final design subjected to cylindrical bending at 10°–90° using CST deformation tools to validate performance under realistic wearable deployment conditions.


---

## Repository Structure

```
├── CST/
│   ├── L_Slot2_GraphenePDMS/                    # Final design — flat
│   ├── L_Slot2_GraphenePDMS bent 10deg/         # Bending simulations
│   ├── L_Slot2_GraphenePDMS bent 90deg/
│   ├── L_Slot2_GraphenePDMS sheet convertion/
│   ├── L_Slot2_GrapheneFR4/                     # Material comparisons
│   ├── L_Slot2_GrapheneDuroid5880/
│   ├── L_Slot2_CuFR4/                           # Copper-FR4 baseline
│   ├── L_Slot2_CuDuroid5880/
│   ├── L_Slot2_AuFR4/
│   ├── L_Slot2_AuDuroid5880/
│   ├── S_Cut_Antenna/                           # S-slot geometry
│   ├── S_Cut_Antenna_90deg_bend/
│   ├── C_Cut_Antenna/                           # C-slot geometry
│   ├── GraphenePDMS_Fab/                        # Fabrication-ready model
│   ├── Graphene_PDMS_Antenna_v1/
│   ├── meander_antenna_woB/                     # Meander line exploration
│   ├── Microstrip Patch Antenna/                # v1 — basic patch
│   ├── Microstrip Patch Antenna 2/              # v2 iterations
│   ├── Microstrip Patch Antenna 3/
│   ├── Microstrip Patch Antenna Graphene/       # Graphene patch
│   ├── Microstrip Patch Antenna with cuts Graphene v1-v4/  # E-slot evolution
│   ├── Meta material patch antenna/             # Metamaterial explorations
│   ├── Meta material patch antenna - bent 5/10/15 deg/
│   └── Teammates/                               # Teammate CST designs
│       ├── double_split_ring.cst
│       ├── meta1.cst
│       └── Microsrtip_Antenna.cst
│
├── FINAL_CAPSTONE_P3_REPORT.pdf                 # Full project report
├── Capstone Feasibility_PPT.pptx
├── Capstone P2 ISA1 PPT.pdf
├── Capstone P3 ISA1 PPT.pdf
├── P3_Individual contribution form 2025_Manthan B T.pdf
├── Teammates/                                   # Teammate contribution forms
├── Ref/                                         # Research references (Phase 1-3)
└── README.md
```

---

## Publication

> **Graphene-Based Conformal Antenna for Military Wearable Communications in the X-Band**
> IEEE ANTS 2025
> [https://ieeexplore.ieee.org/document/11429791](https://ieeexplore.ieee.org/document/11429791)

---

## Author

**Manthan B T** — [github.com/manthan-bt](https://github.com/manthan-bt)
PES University, Bengaluru — Department of ECE, 2022–2026
