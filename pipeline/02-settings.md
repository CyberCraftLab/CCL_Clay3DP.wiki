# 2. Review Settings

Click **SETTINGS** at the top right of the panel. The Settings dialog groups every parameter into five boxes:

![The Settings dialog](uploads/screenshots/settings-dialog.png)

| Group | What you set there |
|---|---|
| **Clay Material** (left, top) | Clay preset, bead diameter, max overhang, density, water %, shrinkage compensation |
| **Build Volume** (left, bottom) | Width × Depth × Height of the printable envelope, centred on the origin |
| **Tool / Nozzle** (middle, top) | Which nozzle frame the robot uses (`T10`, `T11`, `T12`) |
| **Toolpath** (middle) | Base raft, Spiral vs Layer slice, bracing, layer height, direction, frame spacing |
| **Robot / Extruder** (right) | Feed rate, wrist-speed limit, extruder S-value, RoboDK paths, project name |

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
| Nozzle tool | T10 | Must match the nozzle actually mounted on the robot |
| Station template | `…\robodk_station\3DP_v0.4.rdk` | From the release bundle |

## OK unlocks the workflow

The first time you click **OK** in a Rhino session, the panel's workflow unlocks: step **01** turns active, and **02**, **03**, **RUN ALL** and **PREVIEW CLAY** become clickable. This is deliberate. It stops you from printing with values left over from someone else's session.

| Before Settings → OK | After Settings → OK |
|---|---|
| ![Panel locked](uploads/screenshots/panel-locked.png) | ![Panel unlocked](uploads/screenshots/panel-unlocked.png) |

**OK** also saves the settings to disk, so they are there the next time you open Rhino. You still have to click OK once per session.

**Cancel** closes the dialog without changing anything.

## Changing settings after a slice

If you have already sliced and then change settings, **OK re-runs the slice** on the same part with the new values. You don't have to click Slice again. This is handy for tweaking layer height, frame spacing or shrinkage and watching the toolpath update.

The exception is **Layer slice + Outer Wall Bracing**. It asks questions on the command line, so after OK you click **PICK GEOMETRY & SLICE** yourself.

## Quick switches on the panel

You don't have to open the dialog for the two most common changes:

- **PORCELAIN / STONEWARE / EARTHENWARE** applies that clay preset (bead diameter, max overhang, density, layer-bond ratio). The *Clay material* card updates immediately.
- **SPIRAL SLICE / LAYER SLICE** switches the toolpath mode. The summary under **01 Slice** updates.

Both take effect immediately for the next slice. They are written to disk the next time you click **OK** in Settings.

## Import / Export

**Export…** (bottom left) saves the whole configuration to a `.json` file of your choice. **Import…** loads one into the dialog; nothing is applied until you click **OK**. Use this to:

- keep a known-good configuration next to a part file,
- share a setup between lab computers,
- save the state before an experiment, so you can go back.

Next: [3. Slice](03-slice).
