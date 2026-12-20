# 6. Simulate + post-process in RoboDK

After [Send](05-send), and once the panel says *"the program is ready"*, RoboDK holds a robot program, but it exists only inside RoboDK. This step checks it in simulation and then writes the **`.nc` file** the KUKA controller runs. The bundled CCL post-processor does that conversion.

## 1. Simulate

The panel only checks that the robot can reach the whole path. Collisions show up here.

Double-click the program at the bottom of the station tree (e.g. `3DP_T10_F30_S250_LH1.5`). The robot carries the build plate under the fixed nozzle through the whole print. Use the simulation speed control in the toolbar to speed it up.

![Simulation mid-print](uploads/screenshots/robodk-simulation.jpg)

Stop and go back to Rhino if you see:

- a red machining project or program icon (part of the path unreachable);
- the plate or the arm touching the extruder rack or the podests;
- sudden wrist flips. Compare with the **Robot** heatmap in [Analyze](04-analyze).

## 2. Generate the `.nc` file

1. Right-click the program in the station tree.
2. Choose **Generate robot program** (`F6`). RoboDK runs the post-processor and saves the `.nc` file.
   **Generate robot program as…** (`Shift+F6`) asks where to save it first. Use that one to save straight to the lab's transfer folder.

You never pick the post-processor yourself: the robot in the CCL station is already set to **`KUKA_CNC_2_1_ISG_CCL_3DP_WIP_MS_S_INT_HSC_WAIT_S_DELAY`**. That file must exist in `C:\RoboDK\Posts\` ([Install — step 3](install#3-install-the-kuka-post-processor-in-robodk)). If it's missing, RoboDK asks you to pick a post from a list. Cancel, install the file and try again. Don't pick another KUKA post: its output won't run correctly on the cell.

The file is named after the program, without the dot in the layer height: `3DP_T10_F30_S250_LH1.5` → `3DP_T10_F30_S250_LH15.nc`.

## 3. Read the file before you print

This excerpt is real output for a 21,261-point spiral vase (T10, 30 mm/s, S250, travel 20 mm/s). The comments on the right were added for this page.

```
; program: 3DP_T10_F30_S250_LH15()
; CyberCraft Lab, OTH Regensburg
N1 G90                                   absolute coordinates
N2 #CS OFF ALL
N3 #CS DEF[1][0.0000,…]
N4 #CS ON[1]
; Using Reference T10: X474 Y895 Z659 A-90 B0 C180        nozzle frame
; Using Tool BasePlate02: X-54 Y0 Z200 A0 B-90 C0         build plate
N5 M5
N6 T10 M6                                ← nozzle tool, must match Settings
N7 #TRAFO OFF
N8 #TRAFO ON
N9 M3 S1                                 extruder enabled at S1 = no flow
N10 #MCS ON
N11 G01 X-49.24 Y-54.64 … F3000          joint move to the start pose (50 mm/s)
N12 #MCS OFF
N13 #HSC ON [BSPLINE PATH_DEV 0.2000 TRACK_DEV 5.0000]    ← smoothing on
N14 G01 X474.0000 Y839.9961 Z658.9900 … F1200.000         approach at travel speed
N15 S250                                 ← extruder on at the first point
N16 G01 X474.0000 Y839.9961 Z658.9900 …
N17 G01 X474.9988 Y840.0052 Z658.9900 … F1800.000         printing, 30 mm/s
…   21,000 print moves …
N21271 G01 X469.0178 Y859.7876 Z530.0234 …
S1                                       ← extruder off 0.25 s before the end
N21272 G01 X469.3500 Y859.7381 Z530.0210 …
…
N21277 G01 X474.0000 Y859.4200 Z529.9900 …                last print point
N21278 G01 X474.0000 Y859.4200 Z529.9900 … F1200.000
N21279 G01 X474.0000 Y859.4200 Z429.9900 …                retract: plate moves 100 mm away from the nozzle
N21280 #HSC OFF                          ← smoothing off
N21281 M5
N21282 #TRAFO OFF
N21283 #CS OFF ALL
N21284 M30                               end of program
```

Checklist:

- [ ] **`T<n> M6`** near the top matches the nozzle on the extruder (T10 / T11 / T12).
- [ ] **`S<spindle>`** comes right before the first print move. It must not be followed by an `S1` before the print starts.
- [ ] **One `S1`** just before the end of each print pass, then the retract. The extruder must never come back on (`S<spindle>`) during a retract.
- [ ] **`#HSC ON […]`** before the first print move and **`#HSC OFF`** after the retract.
- [ ] **Feeds**: `F` is in mm/min, so 30 mm/s shows as `F1800.000`.
- [ ] **`G4 X…`** dwells, if any, are in **seconds**. The plugin's own programs contain none. See [G-code conventions](gcode-conventions).

The early `S1` line has no `N` number because the post inserts it afterwards. Block numbers are optional in this G-code dialect.

## What the post-processor changes

The post is RoboDK's KUKA CNC 2.1 ISG Kernel post (Apache-2.0) with CCL changes. The full list is in its file header and in [NOTICE](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/NOTICE).

| Change | What you see in the `.nc` | Why |
|---|---|---|
| Tool change from the reference frame | `T10 M6` | Selects the nozzle the program was made for |
| `#HSC` smoothing only around linear moves | `#HSC ON [BSPLINE PATH_DEV 0.2 TRACK_DEV 5.0]` … `#HSC OFF` | Continuous motion with no stops between points. Switching it off before joint moves avoids KUKA CNC error 120102 |
| Joint moves as controlled linear moves | `G01 … F3000` instead of `G00` | Approach and retract stay at a predictable 50 mm/s |
| Extruder-off lead | `S1` moved 0.25 s of travel earlier | Clay keeps flowing about 0.25 s after the command, so the bead now ends where the path ends |
| Retract lookahead | `S1` moved 10 points before a lift-off, `S<n>` re-issued after the plunge | For imported G-code with several print passes. Plugin programs have one retract at the very end |
| Dwell in seconds | `G4 X<sec>` | RoboDK pauses are in ms; KUKA CNC expects seconds |
| Cleaner S values | `S250`, not `S250.0` | |
| Zone data ignored | no per-move blending | `#HSC` does the blending |

Tuning values (`EXTRUDER_OFF_DELAY_S`, `RETRACT_LOOKAHEAD_POINTS`, `PATH_DEV`, …) are constants at the top of the `.py` file. Change them in the code repo and redeploy. Don't edit the copy in `C:\RoboDK\Posts\` directly, or the lab ends up with versions that don't match.

If the file looks wrong, the post in `C:\RoboDK\Posts\` is probably outdated. Copy it again from the release bundle or the repo's `PostProcessor/` folder.

## Where the file goes

**Generate robot program** saves into RoboDK's program folder. **Generate robot program as…** lets you choose. Either way, copy the `.nc` to the controller the way [7. Run on the robot](07-run) describes.

Next: [7. Run on the robot](07-run).
