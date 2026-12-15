# Filament inventory

Photographed 2026-11-25. All 1.75 mm. "Left" = remaining amount, `?` = not known yet.
Temperatures are the maker's label values; our Orca preset is in the last column.

| # | Brand / line | Material | Colour | Size | Label nozzle / bed | Codes | Left | Orca preset |
|---|---|---|---|---|---|---|---|---|
| 1 | PrimaSelect (Prima Creator) | ABS | Black | 2.5 kg | 220-250 / 80-100 | PS-ABS-175-2500-BK | ? (looks low) | ABS |
| 2 | PrimaSelect | ABS | Red | 1 kg | 220-250 / 80-100 | PS-ABS-175-1000-RD | almost empty (open spool) | ABS |
| 3 | PrimaSelect | ABS | Red | 1 kg | 220-250 / 80-100 | PS-ABS-175-1000-RD, EAN 7340002120041 | **unopened** (full) | ABS |
| 4 | R3D Filament | ABS | Red | 1 kg | 220-260 / - | - | ? | ABS |
| 5 | eco (Creative Tools, 3DP-filament.creativetools.se) | ABS | Dark grey | 1 kg | 230-250 / - | - | ? - **loaded in the printer** (2026-12-01) | ABS eco |
| 6 | eco (Creative Tools) | ABS | Light grey | 1 kg | 230-250 / - | - | ? | ABS eco |
| 7 | eco (Creative Tools) | ABS | Light grey | 1 kg | - | 3301828 "ECO - ABS - 1.75mm - Ljusgrå" | **unopened** (full) | ABS eco |
| 8 | ScapeFill (scape.se, made in EU) | ABS | Silver | 1 kg | 245 +-10 / 90-110 | 785022 | ? | ABS |
| 9 | Unbranded | ABS | White | 1 kg? | 230-270 / - | 100021, S/N 0724001021Z | **unopened** (full) | ABS |
| 10 | Clas Ohlson Universal | PETG | Black (assumed: article suffix -1 = black) | 1 kg | 220-245 / - | 38-9247-1, B/N 2202123127 | ? | PETG |
| 11 | Clas Ohlson Universal | PETG | Black | 1 kg | 220-240 / - | 38-9247-1, Lot 20061197931 | ? | PETG |
| 12 | Xingtongzhilian | PETG | Transparent | 1 kg | 210-230 / 55-78 | X001GPOEIZ | **unopened** (full) | PETG |
| 13 | Clas Ohlson Universal | PLA | Yellow | 1 kg | 190-220 / - | 38-7986-8, Lot 180771597 | ? | PLA |
| 14 | Clas Ohlson Universal | PLA | Green | 1 kg | 190-220 / - | 38-7986-5, Lot 19011166277 | ? | PLA |
| 15 | Clas Ohlson Universal | PLA | White | 1 kg | 190-220 / - | 38-7986-2, B/N 21051216573 | ? | PLA |
| 16 | Unbranded "Flexible filament-07" | TPU (hardness unknown) | Black | 0.8 kg | - | SKU 741000059-0, made 2019-03-25 | **unopened** (full) | TPU 95A |
| 17 | Unbranded "PA (Nylon) filament" | PA | Black | 1 kg | handwritten "250-275" (unknown author, not a maker value) | SKU 741000045-0, made 2019-01-15 | opened, unused (full) - dry before use | PA Nylon |
| 18 | Frontierfila | POM | White | 1 kg | 210-270 (start 250) / 80-100 | - | slightly used (vacuum bag + humidity card) | POM |
| 19 | Clas Ohlson Universal | PLA | Black | 1 kg | 190-220 / - | 38-7986-1, Lot 20061197165 | ? (part used) | PLA |
| 20 | PrimaSelect | ABS | Red | 1 kg | 220-250 / 80-100 | PS-ABS-175-1000-RD | ~1/4 (separate spool) | ABS |
| 21 | R3D Filament | ABS | Black | 1 kg | 220-260 / - | - | ? (was loaded until 2026-12-01) | ABS |
| 22 | ScapeFill (scape.se)? - from memory, not photographed | PLA | Transparent | 1 kg? | ? | ? | ? | PLA |

## Purchases
| Date | Shop | Item | Qty | Price incl. VAT | Per kg |
|---|---|---|---|---|---|
| 2025-04-11 | 3D Prima (3dprima.com), invoice 45139551 | PrimaSelect ABS Red 1 kg (EAN 7340002120041) | 4 | 209.30 SEK each | ~209 SEK |
| 2025-04-11 | 3D Prima, same invoice | PrimaSelect ABS Black 2.5 kg (EAN 7340002124117) | 2 | 489.30 SEK each | ~196 SEK |

Freight 159.90 SEK incl. VAT on that order. Of the 4 red: #2, #3, #20 seen (1 not seen). Of the 2 black 2.5 kg: #1 seen (1 not seen).

## Dimensional compensation per filament (Orca process settings)
`xy_hole_compensation` / `xy_contour_compensation` live in the process presets (Strong, HPM), so set them
when switching filament. Measure with `CALIB_PLATE MATERIAL=ABS ONLY=holes` (tools/gen_holes.py).

| Spools | Hole comp | Contour comp | Source |
|---|---|---|---|
| eco ABS #5 (dark grey) | +0.10 | +0.07 | HOLES test 2026-12-01 (holes -0.20, ODs -0.14 in diameter) |
| eco ABS #6/#7 (light grey) | +0.10? | +0.07? | assumed from #5 - check, colourants can change it |
| R3D ABS black #21 | ? | -0.05 | old Cura value, not measured with the HOLES test |

## Notes
- Spools from 2019 (TPU #16, PA #17) and anything stored open: dry before use (`DRY_ABS`-style bed
  drying or a filament dryer). PA must be dried every time (4-6 h at 70-80 C) and printed from a dry box.
- PLA/PETG in an enclosed Voron: doors open / lid off, chamber below ~35 C, or heat creep in the
  Rapido.
- POM: "ultimate adhesion challenge" - needs a POM-specific bed surface (e.g. glue stick / Magigoo PP) and
  sticks to almost nothing; test small parts first.
- Per-brand Orca presets (temperature, flow ratio, pressure advance) are made once each brand has been
  calibrated on this printer (flow + PA + max volumetric flow tests after the A/B motor rebuild).
