# G-code conventions

These are the rules every program for CCL-ALTAR-01 follows. Most are built into the plugin and the KUKA post-processor. One (approach/retract speed) depends on a setting, see below. **Never hand-edit a `.nc` file** to get around them.

For an annotated real program, see [6. Simulate + post-process](06-post-process#3-read-the-file-before-you-print).

## Only the post-processor writes G-code

Every program on the controller comes from this chain:

```
Rhino geometry → CCL_Clay3DP plugin → RoboDK → KUKA CNC ISG post → .nc file
```

No hand-written or hand-edited `.nc` files. The post encodes the extruder timing, `#HSC` smoothing, tool change and dwell units below; a hand edit silently drops one of them. If you need something the post doesn't emit, change the post in the code repo, regenerate, test on scrap and redeploy ([Contributing](contributing#post-processor-changes)).

## Extruder: `S<n>` on, `S1` off

The extruder speed is the `S` value.

| Value | Meaning |
|---|---|
| `S1` | Extruder **off**. The smallest valid value, deep inside the calibration's dead zone (S 0 to ~40 gives 0 RPM), so it means true zero flow even if the dead zone drifts a little. See [Calibration](calibration). |
| `S<spindle speed>` | Extruder **on** at the speed from Settings → **Spindle speed**. Sweet spot on CCL-ALTAR-01: S 116–428. |

In a program from the plugin:

- `M3 S1` near the top: extruder enabled but not flowing.
- `S<n>` right before the first print point (RoboDK's path-start event).
- `S1` near the end: RoboDK puts it after the last point, and the post moves it **0.25 s of travel earlier** (`EXTRUDER_OFF_DELAY_S`). Clay keeps flowing for about that long after the command, so the bead ends where the path ends. At 30 mm/s that's 7.5 mm before the end.

For G-code imported into RoboDK with several print passes, the post also handles retracts: it moves `S1` 10 points before each lift-off and re-issues `S<n>` after the plunge. A retract is recognized as a jump in feed of more than 1.3 × the print speed.

**Never** replace `S1` with `S0`, and never let `S<n>` appear during a retract.

## Approach and retract: slow

**Lab convention: plunge and retract at 10 mm/s (`F600`).** Fast vertical moves through wet clay tear the layer below and scar the top surface.

How a plugin program actually moves:

| Move | Speed | Set by |
|---|---|---|
| Joint move to the start pose | `F3000` (50 mm/s) | Fixed in the post (`RAPID_FEED_MM_MIN`) |
| Approach to the first point, retract after the last | `Robot.TravelSpeed` | `settings.json` only, default **166.7 mm/s (`F10002`)** |
| Printing | **Feed rate** | Settings dialog |

The default travel speed is far above the convention. Until it gets a field in the Settings dialog, set it in `%APPDATA%\McNeel\Rhinoceros\8.0\Plug-ins\CCL_Clay3DP\settings.json` (with Rhino closed):

```json
"TravelSpeed": 10.0
```

It sits in the `Robot` section. Check the result in the `.nc`: the move right before `S<n>` and the last move before `#HSC OFF` should show `F600.000`. See [Settings reference](settings-reference).

## Dwell units: ms in, seconds out

| Layer | Command | Unit |
|---|---|---|
| RoboDK pause | `G4 P<value>` | milliseconds |
| KUKA CNC output | `G4 X<value>` | **seconds** |

The post converts (`ms × 0.001`). A `G4 X5000` where you expected 5 s means the post is wrong or outdated: redeploy it. Programs from the plugin contain no dwells; this matters for imported G-code and hand-added RoboDK pauses.

## `#HSC` smoothing

The post wraps the print moves in:

```
#HSC ON [BSPLINE PATH_DEV 0.2000 TRACK_DEV 5.0000]
…
#HSC OFF
```

That makes the controller blend the thousands of short moves into one continuous B-spline instead of stopping at every point. `PATH_DEV 0.2` (mm) is the allowed deviation from the path, `TRACK_DEV 5.0` (degrees) from the orientation. `#HSC` is switched off before every joint move (`#MCS ON`); leaving it on there causes KUKA CNC error 120102.

## Tool change: `T<n> M6`

The program's reference frame is the nozzle chosen in Settings → **Nozzle tool**. The post writes it once near the top:

```
N6 T10 M6
```

One nozzle per program; there are no tool changes during a print. In the RoboDK station `T11` and `T12` are attached to `T10` ([CCL-ALTAR-01](ccl-altar-01#the-robodk-station)). **The `T` number must match the nozzle physically mounted.**

## Quick check before transfer

- [ ] `T1x M6` matches the mounted nozzle
- [ ] `S<n>` right before the first print move, no `S1` straight after it
- [ ] one `S1` near the end of each print pass, no `S<n>` during retracts
- [ ] `#HSC ON […]` / `#HSC OFF` around the print
- [ ] approach and retract at the speed you intended (`F600.000` for the convention)
- [ ] any `G4 X` in seconds

Anything off: don't patch the file. Fix the setting or the post and regenerate.
