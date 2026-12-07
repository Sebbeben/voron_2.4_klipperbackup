# OrcaSlicer profiles - Voron 2.4 350 (Rapido HF 0.4)

Created 2026-11-13. They replace the Cura profile "Voron 2.4 350 ABS".
All presets inherit Orca's own system presets (`Voron 2.4 350 0.4 nozzle`,
`0.20mm Standard @Voron`, `Generic <material> @System`), so only the
differences are stored here.

## Import
1. Download this folder (Mainsail -> Machine -> `orca_profiles`).
2. OrcaSlicer: add the system printer **Voron 2.4 350 0.4 nozzle** first
   (Printer -> Add/Remove printers -> Voron). The user presets inherit from it.
3. File -> Import -> Import Configs... -> select all `.json` files.
4. Select printer `Voron 2.4 350 Rapido 0.4`, process
   `0.20mm Strong @Voron 2.4 350 Rapido` and a filament `... @Voron 2.4 350 Rapido`.
5. Printer settings -> Physical printer: Klipper/Moonraker, host = the Pi's IP
   (upload + start directly from Orca).

Check after import: Orca may show some values as modified/red if the
installed Orca version stores them differently. The values below are the ones
that matter.

## What is different from Cura
| | Cura (old) | Orca (new) |
|---|---|---|
| Accelerations | set in profile but **never sent** (`acceleration_enabled = False`) | sent per feature: outer wall 2000, rest 3000, first layer 500 |
| Speed limit | none, infill 300 mm/s (~22 mm3/s) | capped by filament max volumetric speed |
| ABS nozzle | 240 C | 250 C (255 first layer) |
| Heat soak | `CHAMBER=5/20` -> skipped | `SOAK=20` min for ABS/ASA/PC/PA (used once `heatsoak.cfg` is enabled) |
| Arc welder | on | off (no benefit with Klipper) |
| Start gcode | `#; M190` workaround | `M190 S0` / `M109 S0` stop Orca from adding its own heat-up |

## Filament start values (to be calibrated)
| Profile | Nozzle | Bed | Fan | Max flow mm3/s | Notes |
|---|---|---|---|---|---|
| ABS | 250 / 255 | 105 / 110 | 15-40 % | **18** | enclosure closed - **calibrated 2026-11-27**, see below |
| ASA | 255 / 260 | 105 / 110 | 20-50 % | 15 | enclosure closed |
| PLA | 215 / 220 | 60 / 65 | 100 % | 15 | **door/lid open** - heat creep risk |
| PETG | 240 / 245 | 80 / 85 | 30-60 % | 12 | textured PEI |
| TPU 95A | 230 | 50 | 50-100 % | 3.5 | short retraction, no z-hop |
| PA Nylon | 260 | 90 | 0-20 % | 8 | **dry first**, glue stick |
| POM | 220 / 225 | 110 | 0-20 % | 8 | experimental, needs special build surface |

Flow ratio 0.98 (start value after the 2026-11-27 rotation_distance calibration) for the uncalibrated materials; run flow tiles to confirm. ABS is calibrated (0.99), ABS eco 1.00. TPU uses 1.0.

## ABS - calibrated 2026-11-27 (R3D ABS black, Rapido HF 0.4)
Done with our own test generators (`tools/gen_*.py`, one plate) after the Orbiter tension was raised and
Klipper `rotation_distance` re-calibrated to 4.703 (100 mm in = 100 mm fed). Best microscope photos: `~/calibration/`.

| Setting | Value | Where | Test result |
|---|---|---|---|
| rotation_distance | 4.703 | printer.cfg | 4.544 fed 103.5 mm after the tension fix |
| Pressure advance | 0.045 | printer.cfg | 0.04-0.045 even; 0.0475+ gap at fast->slow |
| Nozzle temp | 250 C | filament | tower 265-235: 265/260 rough overhangs, 245-255 clean |
| Flow ratio | 0.99 | filament | 0.97 and lower grooves, 1.00+ bulging at turns |
| Retraction | 0.5 mm | printer + filament | 0.2 strings across, 0.4+ clean |
| Max volumetric | 18 mm3/s (22 at 260 C) | filament | in-air feed: 20 -> 97 %, 24 -> 94 %, 28 skips steps at 250 C |

Fine wisps that remain on travel (same at 0.4 and 1.2 mm retraction) point to moisture: dry with `DRY_ABS`.

## ABS eco - calibrated 2026-12-01 (Creative Tools eco ABS dark grey, spool #5)
Own filament preset `ABS eco @Voron 2.4 350 Rapido` (the plain ABS preset stays for R3D/PrimaSelect).
One CALIB_PLATE (`tools/calib_plate.py`), photos via the USB microscope.

| Setting | Value | Where | Test result |
|---|---|---|---|
| Nozzle temp | 250 C | filament | tower 265-235 all fine; hair-thin strings 245-255, smoothest walls 235-245; 250 kept for layer strength |
| Flow ratio | 1.00 | filament | tiles 0.92-1.06: grooves up to 0.99 (camera), ridges from 1.04; fingernail 0.99-1.00 |
| Pressure advance | 0.045 | filament (SET_PRESSURE_ADVANCE) | 0.05-0.07 too high (bulge slow->fast, thin fast->slow), worse with PA; lower lines not photographed |
| Retraction | 0.5 mm | printer + filament | 0.2 strings, 0.4+ clean |
| Max volumetric | 21 mm3/s | filament | vase 14-28 at 250 C: 26 fine, outer lines split off at 28 |
| Bridges | bridge flow default | process | 10-50 mm all hold at 0.95, small gaps between strands from 30 mm |
| Holes | `xy_hole_compensation` +0.10 | process | every hole 2-20 mm prints 0.20 mm small in diameter (calipers) |
| Outer contours | `xy_contour_compensation` +0.07 | process | ring ODs 0.14 mm small; no measurable shrink (fit -0.12 %), `filament_shrink` 100 % |

XY compensation is a process setting, not a filament one: the Strong/HPM processes now hold the eco values.
R3D black used -0.05 (contour, from the Cura days, never measured with the HOLES test). When switching
filament, set both values from FILAMENT_INVENTORY.md, or run `CALIB_PLATE MATERIAL=ABS ONLY=holes` for a new one.

## Calibration order (once the printer moves)
1. Extruder `rotation_distance` in Klipper (then set flow ratio back towards 1.0)
2. Orca -> Calibration -> Temperature tower (per material)
3. Orca -> Calibration -> Max volumetric speed -> set ~80 % of the result
4. Orca -> Calibration -> Pressure advance (per material) -> enable PA in the filament profile
5. Orca -> Calibration -> Flow rate (pass 1 + 2)
6. After input shaper: raise accelerations here **and** `max_accel` in printer.cfg

## hpm/ - home power monitor enclosure test prints (added 2026-11-24)
Adapted from the HPM project's presets (`hpm_print_voron.zip`, `PRINTING.md`) to this printer: printer
`Voron 2.4 350 Rapido 0.4` instead of the stock `Voron 2.4 350 0.4 nozzle`, and our ABS + `0.20mm Strong`
values instead of Orca's generic ones. Orca user presets cannot inherit other user presets, so the values are copied.

| Preset | Based on | HPM changes |
|---|---|---|
| `HPM ABS @Voron 2.4 350 Rapido` | our ABS (250/255 C, bed 105/110, flow 0.99, 18 mm3/s) | XY shrink 100 % (2026-12-07: was 99.5 %, double-compensated with the process xy_contour_compensation), fan 10-30 %, off 3 layers |
| `HPM enclosure base ABS ...` | our 0.20mm Strong (speeds, accels, seam, xy comp - eco ABS values) | first layer 0.2, Arachne 3 walls, 5/4 shells, 40 % gyroid, **no brim**, no supports |
| `HPM enclosure cover ABS ...` | same | as base but 30 % gyroid, outer brim 5 mm, tree supports on plate only, 40 deg |

Import: File -> Import -> Import Configs, the three files in `hpm/`. With the temporary V6 nozzle lower the
filament's max volumetric speed to ~10. First print = fit test: check the latch gaps, the cover lip (0.2 mm per
side) and the rail slots. Tight holes: `xy_hole_compensation` (holes only, now +0.10) - `xy_contour_compensation` (outer contours only, now +0.07; was -0.05 for R3D black). Values from the HOLES test (CALIB_PLATE, tools/gen_holes.py). Seams (2026-12-01): `seam_gap 15%`, `wipe_on_loops`, `staggered_inner_seams` in the Strong and HPM process profiles - the seam blob of a hole wall otherwise sticks into the hole and makes pins bind; the calibration generators do the same. For holes where it matters, paint the seam to a side where it does no harm.
