# 7. Run on the robot

Outside the plugin, outside RoboDK. The post-processed `.nc` file is now ready to load on the **KUKA CNC ISG 2.1 controller** and run on the physical CCL-ALTAR-01 cell. This page captures the lab's pre-flight + run-time checklist.

> 📷 _The KUKA controller display showing the loaded program and the start button highlighted._

## Pre-flight checks

Before you load the program:

| Check | What to verify |
|---|---|
| **Clay loaded** | Ram is full or topped up; no air pockets; nozzle wiped |
| **Build plate clean** | Previous skirt + part removed; surface flat and dry |
| **Nozzle matches** | The mounted nozzle is the one in the program's `T<n> M6` line (T10 / T11 / T12) |
| **Ratio pot at 1** | Front-panel auger/ram ratio confirmed at `1` (the calibrated position — see [Calibration](calibration)) |
| **Cell clear** | No tools or fingers in the work envelope; door / fence in place |
| **E-stop tested** | Quick test of the E-stop response time |

## Loading the program

The lab's transfer mechanism (USB stick or shared folder) puts the `.nc` file onto the controller's drive. From the controller HMI:

1. Navigate to the program location.
2. Open the program and check the filename matches what RoboDK generated (e.g. `3DP_T10_F30_S250_LH15.nc`).
3. Look at the first lines on the HMI: `T<n> M6` must match the mounted nozzle and `S<n>` must match your spindle speed. See the [checklist](06-post-process#3-read-the-file-before-you-print).

> 📷 _Controller HMI showing the program loaded, with the first few lines of G-code visible._

## Dry run (recommended on every new geometry)

For any part you haven't run before, do a **dry run with the extruder off** first:

1. Disable the extruder at its control unit, or leave the ram empty. Don't edit the `.nc` to do it: the program must stay exactly as generated.
2. Run the program.
3. Watch the robot motion — does it match the RoboDK simulation?
4. Confirm no collision, no wrist limit hit, no unexpected reorientation.

If the dry run is clean, run again with the extruder enabled.

## Real run

1. Re-enable the extruder.
2. Trigger the program from the HMI.
3. Watch the **first three layers**:
   - Skirt prints cleanly and adheres
   - Layer 1 of the part sits on the skirt without lifting it
   - Layer 2 bonds to layer 1 (no air gap visible from the side)
4. Once layer ~5 is down and stable, you can step away — the rest of the print typically just runs.

> 📷 _A successful first three layers in progress on the build plate._

## During the print

- **Watch for wobble.** If the tower starts oscillating, the speed is too high for the clay's water content. See [Materials](materials) for the water% / nozzle / speed relationship.
- **Watch for under-extrusion.** Thin or breaking beads → SPD too low for the chosen feed rate. Re-check the SPD value vs the [calibration curve](calibration#current-calibration-ccl-altar-01-ratio-pot--1).
- **Watch for clay starvation.** If the ram bottoms out mid-print, the part fails. Plan ram refills around layer count and known [flow rate](calibration).

> 📷 _A finished print on the build plate, ready for unmolding and drying._

## Safety conventions

- Every print pass ends with `S1` (extruder off, true zero flow). Never change it in the `.nc` file.
- Approach and retract should run at 10 mm/s (`F600`); fast vertical moves tear the layer below. The speed comes from `Robot.TravelSpeed`, so check it in the `.nc` before the run. See [G-code conventions](gcode-conventions#approach-and-retract-slow).
- [G-code conventions](gcode-conventions) has the full list.

## After the run

1. Note any issues in the lab log — geometry, settings, observed defects, photos.
2. If running a [lab study](lab-studies), file the result there.
3. Report G-code surprises (unexpected dwells, missing tool change, wrong `S` timing) as a [GitHub issue](https://github.com/CyberCraftLab/CCL_Clay3DP/issues) with the `.nc` attached. See [Contributing](contributing#reporting-issues).

End of pipeline.
