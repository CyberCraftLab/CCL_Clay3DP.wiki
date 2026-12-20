# 2. Review Settings

Click **SETTINGS** at the top right of the panel. The Settings dialog groups every parameter into five boxes:

![The Settings dialog](uploads/screenshots/settings-dialog.png)

| Group | What you set there |
|---|---|
| **Clay Material** (left, top) | Clay preset, bead diameter, max overhang, density, water %, shrinkage compensation |
| **Build Volume** (left, bottom) | Width × Depth × Height of the printable envelope, centred on the origin |
| **Tool / Nozzle** (middle, top) | Which nozzle frame the robot uses (`T10`, `T11`, `T12`) |
| **Toolpath** (middle) | Base raft, Spiral vs Layer slice, bracing, layer height, direction, frame spacing |
| **Robot / Extruder** (right) | Feed rate, travel speed, wrist-speed limit, extruder S-value, RoboDK paths, project name |

Hover over any field label to see a tooltip. Every field (meaning, unit, default, range) is in the [Settings reference](settings-reference).

## A good first setup

For a first spiral print with the lab's StoneFlower BIG extruder and the 2.5 mm nozzle:

| Field | Start with | Why |
|---|---|---|
| Preset | Stoneware | The lab's default clay body |
| Bead diameter | 2.5–3.0 mm | About the nozzle diameter. It sets the wall thickness of a spiral part. |
| Layer height | 1.5–2.0 mm | Must be **≤ bead diameter**. About 0.6× the bead gives good bonding. |
| Frame spacing | 1.0–2.0 mm | Smaller is smoother but gives a longer program |
| Feed rate | 30 mm/s | Inside the extruder's 30–45 mm/s sweet spot ([Extruder](extruder)) |
| Spindle speed (S) | 116–428 | The extruder's 1–3 rot/s sweet spot ([Calibration](calibration)) |
| Travel speed | 10 mm/s | Slow approach and retract, so the nozzle doesn't tear the wet layer below |
| Nozzle tool | T10 | Must match the nozzle actually mounted on the robot |
| Station template | `…\robodk_station\3DP_v0.4.rdk` | From the release bundle |

## Problems are shown while you type

![Settings with an orange warning for a low extruder speed and an empty station, a red note for the layer height, and OK disabled](uploads/screenshots/settings-warnings.png)

| Note | Colour | Meaning |
|---|---|---|
| *Larger than the bead* | Red | The layer height can't be sliced. **OK** stays disabled until you lower it or raise the bead diameter. |
| *The extruder may not turn below S50* | Orange | The [calibration](calibration) starts at S50. Below about S40 no clay comes out. |
| *File not found* | Orange | The RoboDK program or the station file isn't at that path |
| *Empty: uses the station open in RoboDK* | Orange | No station template is set. Normally you want `3DP_v0.4.rdk` here. |

Orange notes don't stop you from saving.

## Saved settings are used right away

**OK** saves the settings. The next time you open Rhino, the panel loads them and is **ready to use**; you don't have to open Settings first. Steps 01 and 03 show the main values. Read them before you print, above all if someone else used the computer.

Only in three cases does the panel stay locked until you click **OK** in Settings: on a fresh install, when the saved file can't be read, and when the saved layer height is larger than the bead.

| Fresh install | Ready to use |
|---|---|
| <img src="uploads/screenshots/panel-locked.png" alt="Panel locked" width="380"> | <img src="uploads/screenshots/panel-unlocked.png" alt="Panel ready" width="380"> |

**Cancel** closes the dialog without changing anything, also after an import.

While a slice is running or waiting for an answer on the command line, Settings and the quick switches don't react. Finish or cancel the slice first.

## Changing settings after a slice

If you have already sliced and then change settings, **OK re-runs the slice** on the same part with the new values. You don't have to click Slice again. This is handy for tweaking layer height, frame spacing or shrinkage and watching the toolpath update.

The exception is **Layer slice + Outer Wall Bracing**. It asks questions on the command line, so after OK you click **PICK GEOMETRY & SLICE** yourself.

If you had already sent the part, a message reminds you once that RoboDK still holds the old program. Send again before you print.

## Quick switches on the panel

You don't have to open the dialog for the two most common changes:

- **PORCELAIN / STONEWARE / EARTHENWARE** applies that clay preset (bead diameter, max overhang, density). If you had entered your own clay values, the panel shows what would change and asks first.
- **SPIRAL SLICE / LAYER SLICE** switches the toolpath mode.

Both are **saved immediately** and re-slice the current part, just like a change in Settings.

## Import / Export

**Export…** (bottom left) saves the whole configuration to a `.json` file of your choice. **Import…** loads one into the dialog; nothing is applied until you click **OK**. Use this to:

- keep a known-good configuration next to a part file,
- share a setup between lab computers,
- save the state before an experiment, so you can go back.

Next: [3. Slice](03-slice).
