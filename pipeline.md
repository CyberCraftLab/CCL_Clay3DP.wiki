# The pipeline

Seven steps take you from a Rhino 3D part to a clay print on the robot. Steps 1–5 happen in Rhino, in the Clay3DP panel. Step 6 happens in RoboDK. Step 7 happens at the KUKA controller. Each step has its own page with screenshots.

> **This wiki describes the current source.** The 1.3.0-alpha download is a little older and behaves differently in places: see [what is different in 1.3.0-alpha](releases#not-yet-released).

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
| **SETTINGS** | Opens the Settings dialog. Needed first only on a fresh install. | [2](02-settings) |
| **Clay material** card | Shows the active clay preset, bead diameter and max overhang (plus shrinkage %, if enabled) | [2](02-settings) |
| **PORCELAIN / STONEWARE / EARTHENWARE** | Quick preset switch. Sets bead diameter, max overhang and density, saves them and re-slices the part. | [2](02-settings) |
| **SPIRAL SLICE / LAYER SLICE** | Quick toolpath-mode switch. Saves and re-slices the part. | [3](03-slice) |
| **01 Slice → PICK GEOMETRY & SLICE** | Asks you to pick a part, moves it to the origin, and bakes the toolpath | [1](01-pick-geometry) + [3](03-slice) |
| **02 Analyze → CLAY / ROBOT / BOTH** | Chooses which heatmap channel to show | [4](04-analyze) |
| **02 Analyze → ANALYZE PRINTABILITY** | Colours the part as a red/yellow/green risk heatmap | [4](04-analyze) |
| **03 Send to RoboDK → SEND TO ROBODK** | Opens RoboDK with your toolpath loaded, generates the program and reports the result | [5](05-send) |
| **RUN ALL** | Pick, slice and analyze in one click, then a summary that asks before anything is sent. See [Run all](#run-all). | 1, 3–5 |
| **PREVIEW CLAY** | Builds a 3D "printed bead" model of the toolpath with a clay material, for visual checks | [4](04-analyze#preview-clay) |
| **Console** (bottom) | Live log: progress, frame count, warnings, errors | all |

The small numbered squares on the left form the **rail**. A step shows a **yellow** border when it is the next one to do, and a **green check** once it is done. Step 03 turns green only when RoboDK has a complete program. Under the step titles you see the settings that will be used, for example *Spiral · 1.5mm layer · CCW* and *Nozzle T10 · S250 / 30mm/s print · 10mm/s travel*. Base and bracing are listed there too when they are on.

<br clear="right">

## Run all

**RUN ALL** asks for a part, slices it and analyzes it with the channel chosen in step 02. Then it shows a summary:

<img src="uploads/screenshots/run-all-summary.png" alt="Run all summary: part size, layers, toolpath length, print time, nozzle and a warning about steep areas" width="420">

- **Print time** is the toolpath length divided by the feed rate. The real print takes longer, because the robot slows down at corners, so it says *at least*.
- **Check first** lists warnings, for example how much of the surface is steeper than the clay's max overhang. They don't stop you from sending.
- **Send to RoboDK** sends it, as in [step 5](05-send). **Close** sends nothing, and so do Enter and Esc. The toolpath stays in Rhino, and you can send it later from step 03.

Run all stops before the summary if you cancel the pick, if the slice is refused, or if the toolpath leaves the build volume.

## Safety gates

Six checks stop bad input before it reaches the robot:

1. **Usable settings.** The workflow buttons stay locked while there are no saved settings, they can't be read, or the layer height is larger than the bead.
2. **Layer height ≤ bead diameter.** A layer taller than the bead cannot bond to the one below. Settings marks it in red and blocks **OK**, and a slice is refused with a popup.
3. **Bracing needs ruled geometry.** Layer + Outer Wall Bracing is refused on free-form parts.
4. **Build volume.** The part is checked against the configured cell envelope before slicing (with a *Cancel / Continue anyway* choice), and the full toolpath is checked again after slicing. If the toolpath overflows, **Send to RoboDK is blocked** until a re-slice fits.
5. **Toolpath up to date.** If the part or the slicing settings changed after the last slice, Send refuses and asks you to slice again.
6. **The robot can follow it.** After a send, the panel warns you if RoboDK's program is incomplete or missing.

None of these checks for **collisions**: always simulate the program in RoboDK.

Details and screenshots: [3. Slice → Safety checks](03-slice#safety-checks) and [5. Send → Popups](05-send#popups-you-may-see).

## Step pages

1. [Pick geometry](01-pick-geometry)
2. [Review Settings](02-settings)
3. [Slice](03-slice)
4. [Analyze](04-analyze)
5. [Send to RoboDK](05-send)
6. [Simulate + post-process in RoboDK](06-post-process)
7. [Run on the robot](07-run)

For the implementation of every gate and cached panel state, see [`ARCHITECTURE.md`](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/ARCHITECTURE.md).
