# Two-Storey RC Frame with Hand-Calculated Wind Loads (STAAD.Pro CONNECT)

A two-storey reinforced-concrete frame in **STAAD.Pro CONNECT Edition** with gravity loads, manually calculated wind loads in four directions, and ULS, uplift and SLS (drift) load combinations.

**Status:** ✅ Analysed. Concrete design not yet run.

![Isometric view](images/01-isometric-view.png)

## Model

| Item | Value (from `Structure1.std`) |
|---|---|
| Plan | 6 m × 8 m, 2 × 2 bays (3 m in X, 4 m in Z), 9 columns |
| Storeys | 2 at 3.0 m; first floor at +3 m, roof at +6 m |
| Elements | 27 joints · 42 members · 8 slab plates |
| Columns | 300 × 300 mm |
| Beams | 250 × 450 mm |
| Slabs | 150 mm plates |
| Material | C25/30 concrete (E = 31 GPa, ν = 0.2, γ = 25 kN/m³) |
| Supports | Fixed |

## Loads

| Case | Load |
|---|---|
| 1 Self-weight | Generated |
| 2 Floor finish (SDL) | 1.5 kN/m² on floor and roof plates |
| 3 Wall load | 3.57 kN/m on first-floor beams |
| 4 Live load (residential) | 2.0 kN/m² on the first floor |
| 5 Roof live load | 0.75 kN/m² on the roof |
| 6–9 Wind +X, −X, +Z, −Z | Column line loads, windward and leeward |

Wind column loads (kN/m):

| Direction | Windward edge / middle columns | Leeward edge / middle columns |
|---|---|---|
| ±X | 0.851 / 1.702 | 0.532 / 1.064 |
| ±Z | 0.612 / 1.223 | 0.346 / 0.692 |

Middle columns carry twice the edge-column load because they have twice the tributary width.

## Load combinations (17)

| ID | Combination |
|---|---|
| 101 | ULS: 1.35G + 1.5Q |
| 102–105 | ULS: 1.35G + 1.5Q + 0.9W (±X, ±Z) |
| 106–109 | ULS: 1.35G + 1.5W + 1.05Q (±X, ±Z) |
| 110–113 | Uplift check: 1.0G + 1.5W (±X, ±Z) |
| 201 | SLS: 1.0G + 1.0Q (characteristic) |
| 202 | SLS: 1.0G + 0.6Q + 0.6W(+X) |
| 203–204 | SLS: 1.0W(+X), 1.0W(+Z) for drift checks |

## Results

| Plan view | Bending moment M<sub>z</sub> | Deflected shape (load 204) |
|---|---|---|
| ![Plan](images/02-plan-view.png) | ![Mz](images/03-bending-moment-mz.png) | ![Deflected shape](images/04-deflected-shape.png) |

## Next steps

- Report the storey drift from combinations 203/204 against a limit (e.g. H/500)
- Run the concrete design and tabulate the support reactions for foundation design

## Files

| File | Description |
|---|---|
| [`Structure1.std`](Structure1.std) | STAAD input file (plain text) |
| `Structure1.*` | STAAD analysis output and support files |
| `images/*.png` | PNG copies of the exported views |

The original screenshot exports (`*.png.tif`, ≈ 10 MB each) are kept locally but excluded from git; PNG copies are in `images/`. Open `Structure1.std` in STAAD.Pro CONNECT Edition and run the analysis.
