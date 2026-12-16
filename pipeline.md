# The pipeline

Seven steps take you from a Rhino 3D part to a clay print on the robot. Steps 1–5 happen in Rhino, in the Clay3DP panel. Step 6 happens in RoboDK. Step 7 happens at the KUKA controller. Each step has its own page with screenshots.

```mermaid
flowchart TD
    Pick[1. Pick geometry] --> Settings
    Settings[2. Review Settings] --> Slice
    Slice[3. Slice] --> Analyze
    Analyze[4. Analyze heatmap] --> Send
    Send[5. Send to RoboDK] --> Post
    Post[6. Simulate + post-process in RoboDK] --> Run
    Run[7. Run on the robot] --> Done([Print done])
```

## The panel, as a map

Open the panel with the `CCL_Clay3DP` command. Every control on it, top to bottom:

<img src="uploads/screenshots/panel-unlocked.png" alt="The Clay3DP panel" width="380" align="right">

| Control | What it does | Step |
|---|---|---|
| **ALPHA 1.3.0** badge | The installed plugin version | — |
| **SETTINGS** | Opens the Settings dialog. Click **OK** once per session to unlock everything below. | [2](02-settings) |
| **Clay material** card | Shows the active clay preset, bead diameter and max overhang (plus shrinkage %, if enabled) | [2](02-settings) |
| **PORCELAIN / STONEWARE / EARTHENWARE** | Quick preset switch. Sets bead diameter, max overhang, density and bond ratio. | [2](02-settings) |
| **SPIRAL SLICE / LAYER SLICE** | Quick toolpath-mode switch | [3](03-slice) |
| **01 Slice → PICK GEOMETRY & SLICE** | Asks you to pick a part, moves it to the origin, and bakes the toolpath | [1](01-pick-geometry) + [3](03-slice) |
| **02 Analyze → CLAY / ROBOT / BOTH** | Chooses which heatmap channel to show | [4](04-analyze) |
| **02 Analyze → ANALYZE PRINTABILITY** | Colours the part as a red/yellow/green risk heatmap | [4](04-analyze) |
| **03 Send to RoboDK → SEND TO ROBODK** | Opens RoboDK with your toolpath loaded and generates the program | [5](05-send) |
| **RUN ALL** | Slice → Analyze → Send in one click (stops early if the slice fails or overflows the build volume) | 3–5 |
| **PREVIEW CLAY** | Builds a 3D "printed bead" model of the toolpath with a clay material, for visual checks | [4](04-analyze#preview-clay) |
| **Console** (bottom) | Live log: progress, frame count, issues, errors | all |

The small numbered squares on the left form the **rail**. A step shows a **yellow** border when it is the next one to do, and a **green check** once it is done. Under each step title, a summary line shows the settings it will use, for example *Spiral · 1.5mm layer · CCW* or *Nozzle T10 · 30mm/s · S30*.

<br clear="right">

## Safety gates

Four checks stop bad input before it reaches the robot:

1. **Settings reviewed.** Every workflow button stays locked until you open Settings and click **OK** in the current Rhino session.
2. **Layer height ≤ bead diameter.** A layer taller than the bead cannot bond to the one below. The slice is refused with a popup.
3. **Bracing needs ruled geometry.** Layer + Outer Wall Bracing is refused on free-form parts.
4. **Build volume.** The part is checked against the configured cell envelope before slicing (with a *Cancel / Continue anyway* choice), and the full toolpath is checked again after slicing. If the toolpath overflows, **Send to RoboDK is blocked** until a re-slice fits.

Details and screenshots of each popup: [3. Slice → Safety checks](03-slice#safety-checks).

## Step pages

1. [Pick geometry](01-pick-geometry)
2. [Review Settings](02-settings)
3. [Slice](03-slice)
4. [Analyze](04-analyze)
5. [Send to RoboDK](05-send)
6. [Simulate + post-process in RoboDK](06-post-process)
7. [Run on the robot](07-run)

For the implementation of every gate and cached panel state, see [`ARCHITECTURE.md`](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/ARCHITECTURE.md).
