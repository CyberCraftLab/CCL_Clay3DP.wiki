# CCL-ALTAR-01 — the lab cell

The **CCL-ALTAR-01** is the CyberCraft Lab's clay 3D printing cell. Everything in this plugin is tuned to drive it. If you're adapting CCL_Clay3DP to a different cell, this page documents the assumptions you'll need to override.

> 📷 _Wide shot of the CCL-ALTAR-01 cell in the lab — robot + extruder + build plate visible — goes here._

## Cell summary

| | |
|---|---|
| **Robot** | KUKA KR 10 R1100-2 (10 kg payload, 1100 mm reach) |
| **Controller** | KUKA CNC ISG 2.1 |
| **End effector** | Robot-held build plate (`BasePlate02` in RoboDK) |
| **Extruder** | Fixed StoneFlower BIG paste extruder — see [Extruder](extruder) |
| **Build volume** | 400 × 400 × 1000 mm (W × D × H), centered on world origin |
| **Default nozzle** | 2.5 mm — see [Settings reference](settings-reference) for the full list |

## Key design choice — robot-held part

Unlike most desktop printers (extruder moves, part is fixed), CCL-ALTAR-01 inverts that: **the robot moves the build plate while the extruder stays still.** This is why all RoboDK frames and the post-processor are organized around `BasePlate02` as the moving tool and the nozzle TCPs (`T10`, `T11`, `T12`) as the references. Switching this convention is non-trivial — the post-processor's tool-change semantics depend on it.

## The RoboDK station

The bundled `robodk_station/3DP_v0.4.rdk` models the cell: robot, extruder rack with the three nozzles, podests and the positioner.

<img src="uploads/screenshots/robodk-station-tree.png" alt="3DP_v0.4 station tree after a Send" width="270" align="right">

What's in the tree (as it looks after a Send):

- **World** holds the static cell geometry: `CCL-Setup_v0.1`, the positioner model, `CCL-Podest_01/02` and the extruder racks `CCL-Rack_01/02`.
- **R1_Reference** is the printing robot:
  - `KUKA KR 10 R1100-2` with its tools. `BasePlate02` is the build plate TCP the plugin uses; the curve `3DP_SpiralCurve` is placed under it.
  - `T10` is the nozzle frame, with `T11` and `T12` attached to it. The other two nozzles are defined relative to T10, so re-teaching T10 moves all three.
  - `Home`, `Target_LIN`, `Target_JOINT`: targets kept in the station; the plugin doesn't use them.
- **R2_Reference** (a second KR 10) and **P1_Reference** (`KUKA KP1-V 500` positioner) are part of the cell model but not used for printing.
- At the bottom: the **machining project** and **program** that Send created (`3DP_T10_F30_S250_LH1.5`). In the saved file the project is called `3DP_Template` and there is no program yet.

The robot's post-processor is set in the station to `KUKA_CNC_2_1_ISG_CCL_3DP_WIP_MS_S_INT_HSC_WAIT_S_DELAY`, so [step 6](06-post-process) never asks for one.

<br clear="right">

### Items the plugin looks up

Send finds these by name. If you rename one, Send fails or uses the wrong item:

| Name | Type | Used for |
|---|---|---|
| `KUKA KR 10 R1100-2` | Robot | The printing arm |
| `BasePlate02` | Tool (robot-held build plate) | TCP of the program; parent of the toolpath curve |
| `T10`, `T11`, `T12` | Reference frames at each nozzle tip | The program's reference: Settings → **Nozzle tool** picks one |
| `3DP_Template` | Curve-follow machining project | Receives the curve and settings and builds the program. If it was saved under a renamed name (`<project>_…`), the plugin falls back to that |

See `RoboDK/RoboDKSubprocess.cs` in the code repo for the lookups.

## Build volume

The default 400 × 400 × 1000 mm envelope is set in **Settings → Build Volume**. The plugin draws a wireframe box on Rhino layer `3DP::Build Volume` so you can visually confirm a part fits before sending. See [Pipeline 3 — Slice](03-slice) for the build-volume safety checks (pre-slice + post-slice).

## Adapting to your own cell

If you're forking this plugin for different hardware, the cell-specific bits live in:

- `Models/RobotSettings.cs` — default RoboDK paths, station template, nozzle dropdown options
- `RoboDK/RoboDKSubprocess.cs` — robot, tool, frame and machining-project names
- `robodk_station/3DP_v0.4.rdk` — the cell model, nozzle frames and the robot's post-processor assignment
- The bundled post-processor `.py` — KUKA-specific G-code dialect

The slicer (`Core/`), printability analyzer (`Analysis/`), and plugin scaffolding (`UI/`, `Settings/`) are generic and need no changes.

See also: [Software stack](software-stack) for how the layers fit together.
