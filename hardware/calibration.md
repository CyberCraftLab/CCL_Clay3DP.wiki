# Calibration data

This page records the S-to-RPM and S-to-flow calibration (S = the `S` value in the G-code, called SPD on the extruder side) measured on the **CCL-ALTAR-01** unit specifically. If you replace the StoneFlower controller, change firmware, or swap the auger/ram ratio away from `1`, this data is no longer valid — re-measure.

> 📷 _Photo of the calibration test rig: graduated cylinder under nozzle, timer, ram-position marker._

## Current calibration (CCL-ALTAR-01, ratio pot = 1)

| Quantity | Equation | Domain |
|---|---|---|
| Auger RPM | `RPM = 0.386 · S + 14.94` | S ≥ 50 |
| Volumetric flow | `Flow [mL/min] = 0.097 · S + 3.75` | S ≥ 50 |

**Per-revolution displacement:** the BIG ram delivers `0.2513 mL` per ram revolution.

**Dead zone:** S 0 to ~40 → 0 RPM. This is why **S1** is the convention for "extruder off" in generated G-code — anywhere in the dead zone is true zero flow, but S1 is the smallest valid command and so is the canonical idle.

**Sweet spot:** the StoneFlower manual recommends 1–3 rev/s for paste-clay extrusion. With the CCL curve, that maps to:

```
1 rev/s = 60 RPM  → S ≈ 117
3 rev/s = 180 RPM → S ≈ 428
```

So the working S range for normal printing is roughly **120–430**.

## When to recalibrate

Re-measure the curve if any of these change:

- Auger / ram ratio pot moved off `1`
- Any other front-panel knob or switch changed from the lab setting
- StoneFlower firmware reflashed
- Stepper or driver swapped
- Significant ram seal or auger-flute wear

## Recalibration procedure (sketch)

1. Park the robot off the build plate; clamp a graduated cylinder under the nozzle.
2. Run a calibration program that holds discrete S values (e.g. 50, 100, 200, 300, 400, 600, 800) for a fixed time each, e.g. 30 s. Generate it through RoboDK and the post-processor like any other program: no hand-written G-code ([G-code conventions](gcode-conventions#only-the-post-processor-writes-g-code)).
3. For each S value record the RPM (auger marker, if visible) and the volume captured.
4. Fit linear regression separately for RPM(S) and Flow(S) over the non-dead-zone range.
5. Update the equations on this page with the new fit and date the change.

> 📷 _Plot of the S→RPM and S→Flow regressions with measured data points._

> ⚠ **Don't extrapolate.** The linear fit is only validated in the measured domain. Below the dead zone, treat as zero flow; above the manufacturer-recommended max, the auger physics gets non-linear.

## Other ratio pot positions

The front panel has positions **0.25, 0.5, 1, 2, 4** for the auger/ram ratio. Only `1` has been characterized. Other positions are valid hardware settings but the S→flow relationship will scale (approximately, not exactly) with the ratio. If you experiment with another position, log it in [Lab studies](lab-studies) and re-fit on this page.

See also: [Materials](materials) for the water-percent / clay-recipe side of extrusion behavior, and [G-code conventions](gcode-conventions) for the S1 idle rule.
