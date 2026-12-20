# Settings reference

Every field in the Settings dialog (panel → **SETTINGS**), in the dialog's own order. Hover over a label in the dialog for the same explanation as a tooltip.

![The Settings dialog](uploads/screenshots/settings-dialog.png)

- **Default** is the value on a fresh install. After that, the dialog shows your last saved values.
- **JSON key** is the name in `settings.json` and in exported files. You only need it if you edit JSON by hand.
- Values that can't work are marked while you type; see [Problems are shown while you type](02-settings#problems-are-shown-while-you-type).

---

## Clay Material

| Field | Unit / range | Default | What it does |
|---|---|---|---|
| **Preset** | Porcelain · Stoneware · Earthenware · Custom | Stoneware | Fills in bead diameter, max overhang and density (table below). Choose **Custom** to keep your own values. |
| **Bead diameter** | mm, 0.5–20 | 3.0 | Width of the extruded clay bead, about the nozzle diameter. Sets the wall thickness of a spiral part, the base-infill spacing (1.5 × bead), the bracing overlap and the Preview Clay bead size. **Layer height must not exceed it.** |
| **Max overhang angle** | °, 1–60 | 20 | How far from vertical the wet clay can lean without sagging. Drives the **Clay** heatmap ([Analyze](04-analyze)). |
| **Material density** | g/cm³, 0.5–5 | 2.2 | Clay-mix density. Saved only; nothing uses it yet. |
| **Water % added** | % of dry mass, 0–30 | 0 | Mix recipe, additive: 6 % = 60 g of water per 1 kg of dry clay. **Recorded only** for now; see [Materials](materials). |
| **Enable shrinkage compensation** | on / off | off | Scales the part up before slicing so that the fired part matches the model |
| **Total shrinkage %** | %, 0–25 | 0 | Combined drying + firing shrinkage. Scale factor `1 / (1 − % / 100)`, about the footprint centre on Z = 0. Stoneware is typically 10–13 %. |

Preset values:

| Preset | Bead Ø | Max overhang | Density |
|---|---|---|---|
| Porcelain | 2.0 mm | 15° | 2.4 g/cm³ |
| Stoneware | 3.0 mm | 20° | 2.2 g/cm³ |
| Earthenware | 5.0 mm | 25° | 1.8 g/cm³ |

The panel's **PORCELAIN / STONEWARE / EARTHENWARE** chips apply the same presets without opening the dialog, and save them.

JSON keys (`Clay.*`): `PresetName`, `BeadDiameter`, `MaxOverhangAngle`, `MaterialDensity`, `WaterPercent`, `EnableShrinkageCompensation`, `ShrinkagePercent`. Older files may also contain `MinLayerBondRatio`, which is ignored.

## Build Volume (mm)

| Field | Unit / range | Default | What it does |
|---|---|---|---|
| **Width (X)** | mm, 1–5000 | 400 | X size of the printable envelope, centred on the origin (±Width/2) |
| **Depth (Y)** | mm, 1–5000 | 400 | Y size, centred on the origin (±Depth/2) |
| **Height (Z)** | mm, 1–5000 | 1000 | From the build plate (Z = 0) up |

Shown as the wireframe box on `3DP::Build Volume`. The part and the toolpath are checked against it; see [Slice → Safety checks](03-slice#safety-checks). Set it to what the robot can actually reach on the cell ([CCL-ALTAR-01](ccl-altar-01)).

JSON keys (`BuildVolume.*`): `Width`, `Depth`, `Height`. Settings files from before 1.2 (with `XMin`/`XMax`/`YMin`/`YMax`) are converted automatically.

## Tool / Nozzle

| Field | Values | Default | What it does |
|---|---|---|---|
| **Nozzle tool** | T10 · T11 · T12 | T10 | Which calibrated nozzle frame of the RoboDK station the program uses. The post-processor writes the matching `T<n> M6` tool change. **It must match the nozzle physically mounted.** |

Per-nozzle parameters (diameter, recommended speeds) are planned in [issue #12](https://github.com/CyberCraftLab/CCL_Clay3DP/issues/12).

JSON key: `Robot.NozzleTool`.

## Toolpath

| Field | Unit / range | Default | What it does |
|---|---|---|---|
| **Enable base (multi-layer raft)** | on / off | off | Prints a raft under the part: per layer, a contour plus ±45° cross-hatch infill. See [Slice → Base raft](03-slice#base-raft-optional). |
| **Base layer count** | 2–10 | 3 | Number of raft layers. More layers grip better but use more clay and time. |
| **Spiral Slice (off = Layer Slice)** | on / off | on | **On:** one continuous spiral (vase mode). **Off:** discrete flat layers. Same as the panel's **SPIRAL / LAYER SLICE** switch. |
| **Outer Wall Bracing (Layer Slice only)** | on / off | off | Adds a bracing rib inside the wall on every layer. **Ruled geometry only.** See [Slice → Outer Wall Bracing](03-slice#outer-wall-bracing). |
| **Bracing contact points** | 4–500 | 60 | How many times per layer the rib touches the outer wall. Independent of frame spacing. |
| **Sinusoidal bracing (off = zigzag)** | on / off | off | Smooth cosine-wave rib instead of a sharp zigzag. Gentler on the robot. |
| **Spiral follows curve normal (Spiral Slice only)** | on / off | off | Tilts the nozzle to follow the surface normal instead of staying vertical. Experimental; shows a warning when switched on. |
| **Layer height** | mm, 0.1–50 | 2.0 | Vertical step between layers (per turn in spiral mode). **Must be ≤ bead diameter**, otherwise **OK** is disabled. Usually 0.5–1.0 × the bead. (In 1.3.0-alpha the default is 4.0, which doesn't fit the default bead: lower it before your first slice.) |
| **Direction** | CCW · CW | CCW | Direction the robot travels around the part |
| **Frame spacing** | mm, 0.1–50 | 10.0 | Distance along the path between robot frames, for the spiral, skirt and raft. Smaller values give smoother curves and a longer program. 1–2 mm is typical for curved parts. |

JSON keys: `Base.EnableBase`, `Base.LayerCount`, and `Helix.*`: `SpiralSlice`, `OuterWallBracing`, `BracingContactPoints`, `SinusoidalBracing`, `SpiralFollowsCurveNormal`, `LayerHeight`, `DirectionCCW`, `FrameSpacingMm`. `Helix.StartAngle` (the spiral start angle, degrees from +X, default 0) still works but is only editable in JSON. Files from before 1.3 that contain `FramesPerLayer` are **not converted**: that key is ignored, and frame spacing falls back to 10 mm. Set it again after upgrading.

## Robot / Extruder

| Field | Unit / range | Default | What it does |
|---|---|---|---|
| **Feed rate** | mm/s, 1–500 | 100 | Nozzle speed along the toolpath while printing. It becomes RoboDK's operation speed and drives the **Robot** heatmap. For clay, 30–45 mm/s is the extruder's sweet spot ([Extruder](extruder)). |
| **Travel speed** | mm/s, 1–500 | 10 | Approach to the first point and retract after the last (RoboDK's rapid speed). Lab convention: **10 mm/s (`F600`)**; fast moves through wet clay tear the layer below. Before 1.3.0 this was JSON-only with a default of 166.7: settings saved by an older version keep their value, so check it after updating. See [G-code conventions](gcode-conventions#approach-and-retract-slow). |
| **Max wrist vel.** | °/s, 1–360 | 90 | Wrist-rotation limit for the **Robot** heatmap. Match it to the KUKA's joint limits. |
| **Spindle speed (S value)** | 0–9999 | 500 | The raw `S` value sent to the extruder when printing starts. On CCL-ALTAR-01 (ratio pot = 1): **RPM = 0.386 · S + 14.94** for S ≥ 50. Sweet spot: S = 116–428 (1–3 rot/s). Below S50 you get a warning. See [Calibration](calibration). |
| **RoboDK executable** | path | `C:\RoboDK\bin\RoboDK.exe` | Where RoboDK is installed. **…** opens a file picker. |
| **Station template** | path | (empty) | The RoboDK station to load, normally `robodk_station\3DP_v0.4.rdk` from the release bundle. **Set it before you send.** If it is empty, the plugin uses the station that is open in RoboDK. |
| **Project name** | text | `3DP` | Name for the RoboDK project. It also appears in the generated program and file names. |

Not in the dialog (JSON only):

| JSON key | Default | What it does |
|---|---|---|
| `Robot.RoboDKPythonExe` | `C:\RoboDK\Python-Embedded\python.exe` | The Python interpreter that drives RoboDK |
| `Robot.RoboDKApiPath` | `C:\RoboDK\Python` | The RoboDK Python API |

---

## Where settings are stored

| What | Where |
|---|---|
| Saved settings | `%APPDATA%\McNeel\Rhinoceros\8.0\Plug-ins\CCL_Clay3DP\settings.json`. Written when you click **OK**, and when you switch the preset or the mode in the panel. A file that can't be read is kept as `settings.unreadable-<date>.json` when you save. |
| Export / Import | **Export…** and **Import…** in the dialog write or read a `.json` file anywhere you choose. An import only fills the dialog; nothing is saved until **OK**. |
| Old formats | The pre-1.2 build volume (`XMin`/`XMax`/…) is converted automatically. Unknown or removed keys (such as `FramesPerLayer`) are ignored, and those fields get their defaults. |

For the schema as code, see `Models/PipelineSettings.cs` and its classes (`ClayMaterialSettings`, `HelixParameters`, `RobotSettings`, `BuildVolumeSettings`, `BaseSettings`) in the code repo.
