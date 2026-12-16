# 5. Send to RoboDK

Click **03 Send to RoboDK** in the panel. The plugin starts RoboDK, or uses the copy already running, and loads the CCL station. It then adds your toolpath as a curve and builds a robot program from it. You don't touch RoboDK until the program is ready.

![RoboDK after Send: CCL station loaded, toolpath curve under BasePlate02, machining project and program at the bottom of the tree](uploads/screenshots/robodk-after-send.jpg)

## Before you click

- **Slice first.** Send uses the last slice. Without one, the console shows `No slice data. Run Slice first.`
- **Station template is set** (Settings → Robot). It should point at `robodk_station\3DP_v0.4.rdk` from the release bundle. If it's empty, the plugin doesn't load any station and uses whatever is open in RoboDK, which only works if that station contains `3DP_Template` (see [CCL-ALTAR-01](ccl-altar-01#items-the-plugin-looks-up)).
- **The KUKA post-processor is in `C:\RoboDK\Posts\`** ([Install — step 3](install#3-install-the-kuka-post-processor-in-robodk)). Send works without it, but you can't generate the `.nc` file in [step 6](06-post-process).
- **Nozzle tool matches the mounted nozzle** (T10 / T11 / T12).

## Popups you may see

**Send blocked — toolpath out of bounds.** The last slice left the build volume. The robot would crash, so Send refuses. Fix the cause (move the part, lower the shrinkage %, or enlarge the build volume) and slice again. See [Slice → Safety checks](03-slice#safety-checks).

**Replace RoboDK session?** RoboDK is already running. Every Send reloads the station from disk, so anything you changed by hand in RoboDK is lost. **No** (the default) cancels the Send.

![Replace RoboDK session? popup](uploads/screenshots/popup-replace-robodk.png)

**RoboDK out of sync.** This appears when you change settings after a Send. Rhino's toolpath was cleared, but RoboDK still holds the old program. Slice and Send again before you print. The plugin never re-sends on its own.

## What Send does

1. **Joins the toolpath.** Skirt, then base (if any), then part, as one continuous curve. That gives one approach at the start of the skirt and one retract after the last point of the part, with no lifts or extruder stops in between.
2. **Writes the points** (position + tool direction) to a temporary JSON file.
3. **Starts a Python script** with RoboDK's own Python (`C:\RoboDK\Python-Embedded\python.exe`). Its output goes to a log file, see [below](#if-something-goes-wrong). Rhino waits up to 5 s to catch fast failures and then hands over; RoboDK keeps working.
4. **Loads the station fresh.** The script clears RoboDK's "unsaved" flag so closing doesn't prompt, closes the current station and opens the template.
5. **Finds the cell items** by name: the robot `KUKA KR 10 R1100-2`, the tool `BasePlate02` (the build plate the robot holds) and the nozzle frame `T10`/`T11`/`T12`.
6. **Adds the curve** `<project>_SpiralCurve` under `BasePlate02` (named so in Layer mode too).
7. **Sets up the machining project.** The template `3DP_Template` is renamed to `<project>_<nozzle>_F<feed>_S<spindle>_LH<layer height>` (e.g. `3DP_T10_F30_S250_LH1.5`) and gets the settings in the table below.
8. **Builds the program.** RoboDK solves the robot motion for every point and creates a program with the same name.

The station on disk is never changed. Don't **Save** in RoboDK, or the renamed project ends up in the template. The plugin can recover from that, but it's cleaner not to.

For the full diagram see [`ARCHITECTURE.md` § 4](https://github.com/CyberCraftLab/CCL_Clay3DP/blob/main/ARCHITECTURE.md).

## What gets sent

| Plugin setting | RoboDK parameter | Effect |
|---|---|---|
| **Feed rate** | `SpeedOperation` | Speed along the curve while printing |
| `TravelSpeed` (JSON only, default 166.7 mm/s) | `SpeedRapid` | Approach and retract speed |
| **Spindle speed** | `CallPathStart` event | `S<value>`: extruder on at the first curve point |
| (always `S1`) | `CallPathFinish` event | Extruder off after the last point. `S1` is the lowest valid value, see [G-code conventions](gcode-conventions) |
| **Nozzle tool** | reference frame | `T10` / `T11` / `T12` becomes the program's reference; the post turns it into `T<n> M6` |
| (always 0) | `ApproachRetractAll` | One approach and one retract for the whole curve |
| (always 1) | `RapidApproachRetract` | Approach and retract run at travel speed |
| (always off) | Rounding | No blending in RoboDK; the KUKA controller smooths with `#HSC` |
| **Project name** + nozzle, feed, spindle, layer height | names | Curve, machining project, program and `.nc` file names |

## Check the result in RoboDK

At the bottom of the station tree you'll find:

- the **machining project** `3DP_T10_F30_S250_LH1.5`, with a green check when the whole path is reachable;
- the **program** with the same name.

<img src="uploads/screenshots/robodk-station-tree.png" alt="Station tree after Send" width="270" align="right">

Double-click the program to simulate it. The robot carries the build plate under the fixed nozzle. Watch for:

- red joints or collision warnings;
- the plate swinging into the extruder rack;
- wrist flips at sharp corners. The **Robot** heatmap in [Analyze](04-analyze) predicts these.

![Simulation mid-print: the robot holds the build plate under nozzle T10](uploads/screenshots/robodk-simulation.jpg)

<br clear="right">

## If something goes wrong

Each Send writes a log to `%TEMP%\ccl_clay3dp_<date>_<time>.log`. The Rhino command line prints its path:

```
[CCL_Clay3DP] RoboDK log: C:\Users\<you>\AppData\Local\Temp\ccl_clay3dp_20261216_194339_829.log
```

A good run looks like this (paths shortened):

```
Loaded 21261 points (skirt + part combined)
  Operation speed: 30.0 mm/s
  Travel speed: 20.0 mm/s
  Spindle: S250
  Nozzle tool: T10
  Layer height: 1.5 mm
Connected to RoboDK
Loaded station: …\robodk_station\3DP_v0.4.rdk
Using robot: KUKA KR 10 R1100-2
Using tool: BasePlate02
Using reference frame: T10
Placed curve under: BasePlate02
Added curve: 3DP_SpiralCurve (21261 points)
Found template: 3DP_Template
Renamed template: 3DP_T10_F30_S250_LH1.5
Machining: SpeedOp=30.0 SpeedRapid=20.0 RapidApproachRetract=1 ApproachRetractAll=0
ProgEvents: start=S250 finish=S1 rounding=off
  setMachiningParameters returned status=1.0, prog valid: True
Renamed program: 3DP_T10_F30_S250_LH1.5
Program generated with status 1.0 (check RoboDK for warnings)
Done
```

`status=1.0` with `prog valid: True` means the whole path was solved. The "(check RoboDK for warnings)" wording appears on successful runs too.

| Symptom in the log or RoboDK | Cause | Fix |
|---|---|---|
| Log stops after `Connected to RoboDK` | A RoboDK dialog is waiting (e.g. a save prompt) | Switch to RoboDK, answer the dialog, Send again |
| `3DP_Template machining project not found` | Station template empty or pointing at the wrong file | Set **Station template** to `3DP_v0.4.rdk` |
| `Warning: tool BasePlate02 not found` | Station is not the CCL station or was renamed | Use the bundled station; see [CCL-ALTAR-01](ccl-altar-01#items-the-plugin-looks-up) |
| Panel console: `RoboDK error: RoboDK Python not found at: …` (no log is written) | RoboDK installed elsewhere | Fix `Robot.RoboDKPythonExe` / `Robot.RoboDKApiPath` in `settings.json` ([Settings reference](settings-reference)) |
| Program shows a red/warning icon, status below 1.0 | Part of the path is unreachable or hits a joint limit | Move the part closer to the centre, check the **Robot** heatmap, slice again |

For first-time setup issues see [Install → Troubleshooting](install#troubleshooting).

Next: [6. Simulate + post-process in RoboDK](06-post-process).
