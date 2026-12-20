# CCL_Clay3DP

A Rhino 8 plugin that turns a Rhino 3D part into a robot program for clay 3D printing on the **CCL-ALTAR-01** cell: geometry in, KUKA program out, with no intermediate STL or hand-written G-code.

> **Status:** Alpha 1.3.0. It is in active use at the CyberCraft Lab, but it is not feature-frozen and has not been independently audited. **Always simulate a generated robot program in RoboDK before running it on real hardware.**

> **This wiki describes the current source.** The 1.3.0-alpha download is a little older and behaves differently in places: see [what is different in 1.3.0-alpha](releases#not-yet-released).

![CCL-ALTAR-01 printing a clay part](uploads/adb4c25e23b3364723ed21b1e6052ada/PXL_20251126_143954175_3.jpg)

## Start here

| If you want to… | Go to |
|---|---|
| Install the plugin, the post-processor and RoboDK | [Install & first run](install) |
| Print your first part, step by step | [The pipeline](pipeline) |
| Look up what a setting does | [Settings reference](settings-reference) |
| Understand the robot cell and the extruder | [CCL-ALTAR-01](ccl-altar-01) · [StoneFlower extruder](extruder) |
| Fix something that went wrong | [Troubleshooting](install#troubleshooting) |

## What it looks like

The plugin lives in one docked panel inside Rhino. The panel walks you through three numbered steps (**01 Slice → 02 Analyze → 03 Send to RoboDK**). A console at the bottom of the panel reports what happened.

![Rhino 8 with the Clay3DP panel docked on the right](uploads/screenshots/rhino-window-panel.jpg)

## Hardware at a glance

| | |
|---|---|
| **Cell** | CCL-ALTAR-01 |
| **Robot** | KUKA KR 10 R1100-2 |
| **Extruder** | StoneFlower BIG (2.5 L ram, `M92 E62.5`) |
| **Default nozzle** | 2.5 mm |
| **Stack** | Rhino 8 → CCL_Clay3DP plugin → RoboDK → KUKA CNC ISG post-processor → KUKA controller |

## How a print is made

1. **Pick geometry.** Model a closed part in Rhino (or import one).
2. **Review Settings.** Pick the clay, nozzle, toolpath mode and robot speeds. Your saved settings are loaded every time; only a fresh install asks you to open Settings first.
3. **Slice.** The plugin moves the part to the build-plate origin and bakes a spiral (vase) or layer-by-layer toolpath, plus a skirt.
4. **Analyze.** A red/yellow/green heatmap shows where the part may sag or where the robot wrist works hard, and the console says how much of it is too steep.
5. **Send to RoboDK.** RoboDK opens the CCL station with your toolpath loaded as a machining project. The panel tells you whether the robot can follow all of it.
6. **Post-process.** RoboDK and the bundled KUKA CNC ISG post-processor turn the program into a `.nc` file.
7. **Run.** Load the `.nc` on the KUKA controller, dry-run it, then print.

The full walkthrough with screenshots: [The pipeline](pipeline).

## What this is (and isn't)

CCL_Clay3DP is developed at the **CyberCraft Lab (CCL)**, Ostbayerische Technische Hochschule (OTH) Regensburg, by Prof. Christophe Barlieb. The plugin is tightly coupled to the CCL-ALTAR-01 cell: named RoboDK frames, a specific KUKA model and a custom post-processor. **It is not a general-purpose clay slicer.**

The source is public under Apache-2.0, and forks for other hardware are welcome. Expect to rewrite `RoboDK/RoboDKSubprocess.cs` and `Models/RobotSettings.cs` to match your station. The spiral slicer, printability analyzer and plugin scaffolding carry over unchanged. See [Adapting to your own lab](contributing#adapting-to-your-own-lab).

## For developers

For the architectural deep-dive (every method, every cached field, every gate), see [`ARCHITECTURE.md`](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/ARCHITECTURE.md) in the code repo.

The [Contributing](contributing) page covers dev environment setup, branch conventions and the lab's specific conventions (Eto popup centering, `S1` idle, G-code only through the post-processor).
