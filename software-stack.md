# Software stack

CCL_Clay3DP is one piece of a five-layer stack. This page documents how the layers fit together and where each is responsible.

```mermaid
flowchart LR
    Rhino[Rhino 8] --> Plugin[CCL_Clay3DP plugin]
    Plugin --> RoboDK[RoboDK]
    RoboDK --> Post[KUKA CNC ISG post]
    Post --> Controller[KUKA CNC ISG 2.1 controller]
```

## Layer 1 — Rhino 8

The user's modeling environment. CCL_Clay3DP is a Rhino 8 plugin (`.dll`); it shows up as a dockable panel inside Rhino, takes a Brep / mesh from the active document, and bakes its output (toolpath, skirt, build-volume box) back into Rhino layers under `3DP::*`.

- **Required version:** Rhino 8 (uses RhinoCommon 8.x and Eto.Forms)
- **Platform:** Windows only — see [Install](install#macos-not-currently-supported) for the macOS plan

## Layer 2 — CCL_Clay3DP plugin

The C# plugin in this repository. Responsibilities:

- Pick geometry, slice it (Spiral or Layer mode)
- Compute frames (positions + normals) along the toolpath
- Run the printability analyzer (clay overhang and robot wrist speed, shown as heatmaps)
- Bake everything back to Rhino layers
- Hand the frames + station settings off to RoboDK via a Python subprocess
- Report whether RoboDK's program is complete

Internal architecture is documented exhaustively in [`ARCHITECTURE.md`](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/ARCHITECTURE.md) at the code repo root. The dependency direction is: **UI → Settings → Analysis → RoboDK → Core → Models** (Models is the leaf, has no deps).

![The panel docked in Rhino with a sliced part](uploads/screenshots/rhino-window-panel.jpg)

## Layer 3 — RoboDK

Robot simulation and program-generation environment. CCL_Clay3DP starts RoboDK (or uses the running copy) through RoboDK's Python API, reloads the bundled `3DP_v0.4.rdk` station, adds the toolpath as a curve under `BasePlate02`, binds it to the `3DP_Template` curve-follow project and lets RoboDK build the robot program. You simulate it and generate the `.nc` file in RoboDK. See [5. Send](05-send) and [6. Post-process](06-post-process).

- **Version:** developed against RoboDK 6.0.x. The bundled `layout6.0.1.ini` only stores the window layout; other versions ignore it.
- **Python:** the plugin uses RoboDK's own Python, `C:\RoboDK\Python-Embedded\python.exe`, with the API in `C:\RoboDK\Python`. No separate Python install is needed. Other paths can be set in `settings.json` ([Settings reference](settings-reference)).
- **Station:** the plugin looks items up by name, see [CCL-ALTAR-01](ccl-altar-01#items-the-plugin-looks-up)

![RoboDK with the CCL station and a generated program](uploads/screenshots/robodk-after-send.jpg)

## Layer 4 — KUKA CNC ISG post processor

The custom post processor, `KUKA_CNC_2_1_ISG_CCL_3DP_WIP_MS_S_INT_HSC_WAIT_S_DELAY.py`, turns the RoboDK program into KUKA CNC ISG G-code with the lab's extensions:

- `#HSC` BSPLINE smoothing for continuous motion (no stops between points)
- `T<N> M6` tool change from the reference frame (T10/T11/T12)
- Extruder-off lead: `S1` is issued 0.25 s of travel before the path ends, because clay keeps flowing after the command
- Retract lookahead for imported G-code with several print passes
- `G4 X<seconds>` dwell (RoboDK pauses are in ms; the post converts them to seconds)

The CCL station's robot is already set to this post, so RoboDK uses it automatically. Details and an annotated example are on [6. Post-process](06-post-process).

The post is bundled with the plugin's release bundle and lives in the `PostProcessor/` subfolder of the code repo. Install per [Install — step 3](install#3-install-the-kuka-post-processor-in-robodk).

## Layer 5 — KUKA CNC ISG 2.1 controller

The robot's actual controller. Receives the G-code program over the lab's transfer mechanism (USB stick or network share, depending on cell config) and runs it on the physical KUKA. The plugin doesn't talk to this layer directly — RoboDK + post-processor produce the file, and a human (or operator script) hand-loads it to the controller.

See [Pipeline 7 — Run on the robot](07-run) for the load-and-run workflow.
