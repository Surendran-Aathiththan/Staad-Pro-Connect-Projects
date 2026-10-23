# STAAD.Pro CONNECT Edition Projects

Building frame models in **STAAD.Pro CONNECT Edition**. My full G+4 analysis, design and foundation project (STAAD.Pro V8i) is in [Staad-pro-v8i-projects](https://github.com/Surendran-Aathiththan/Staad-pro-v8i-projects).

| Project | What it covers | Status |
|---|---|---|
| [g+2: Two-storey RC frame with wind loading](g%2B2) | Eurocode-style ULS/SLS combinations, manually calculated wind loads, uplift and drift cases | ✅ Analysed |
| [Building 01](Building%2001) | 5 × 5 column grid frame geometry with 600 × 400 mm columns and 400 × 400 mm beams | 🟡 Geometry only |
| [g+7](g%2B7) | Early test models for a taller building | 🟡 Not started |

## g+2: Two-storey RC frame with wind loading

![Isometric view](g%2B2/images/01-isometric-view.png)

| Item | Value (from `g+2/Structure1.std`) |
|---|---|
| Geometry | 2 × 2 bays, 6 m × 8 m plan (3 m × 4 m bays), two 3 m storeys (roof at +6 m), 9 columns |
| Members | Columns 300 × 300 mm; beams 250 × 450 mm; 150 mm slabs as 8 plate elements |
| Material | C25/30 concrete (E = 31 GPa, γ = 25 kN/m³) |
| Supports | Fixed |

**Load cases**

| Case | Load |
|---|---|
| 1 Self-weight | Generated |
| 2 Floor finish (SDL) | 1.5 kN/m² on floor and roof plates |
| 3 Wall load | 3.57 kN/m on first-floor beams |
| 4 Live (residential) | 2.0 kN/m² on the floor |
| 5 Roof live | 0.75 kN/m² |
| 6–9 Wind ±X, ±Z | Member loads on windward and leeward columns, calculated by hand (e.g. +X: 0.851 / 1.702 kN/m windward, 0.532 / 1.064 kN/m leeward for edge / middle columns) |

**Load combinations (17)**

- ULS: 1.35G + 1.5Q · 1.35G + 1.5Q + 0.9W (four directions) · 1.35G + 1.5W + 1.05Q (four directions)
- Uplift: 1.0G + 1.5W (four directions)
- SLS: 1.0G + 1.0Q (characteristic) · 1.0G + 0.6Q + 0.6W · 1.0W for drift checks in X and Z

| Plan view | Bending moment M<sub>z</sub> | Deflected shape |
|---|---|---|
| ![Plan](g%2B2/images/02-plan-view.png) | ![Mz](g%2B2/images/03-bending-moment-mz.png) | ![Deflection](g%2B2/images/04-deflected-shape.png) |

**Next steps:** run the concrete design, report the drift under combinations 203/204 against a limit such as H/500, and tabulate the support reactions for foundation design.

## Opening the files

Open the `.std` files in **STAAD.Pro CONNECT Edition** and run the analysis. The `.std` input files are plain text and can be read on GitHub.
