# StoneFlower BIG paste extruder

The CCL-ALTAR-01 cell uses the **2.5 L "BIG" ram** version of the StoneFlower paste extruder — fixed in space, with the robot moving the build plate underneath the nozzle. This page documents what the plugin assumes about the extruder, and the firmware-side knobs that interact with it.

> 📷 _Side-on photo of the StoneFlower BIG extruder mounted in the cell, showing the ram body, auger section, and nozzle._

## Specs at a glance

| Parameter | Value |
|---|---|
| Ram | BIG, 2.5 L, plunger Ø D = 80 mm |
| Drive | NEMA 23 geared stepper, gearbox ratio r = 50, lead-screw pitch p = 2.5 mm |
| Outlet | 1" NPT (needs a pipe adapter; the S/L rams use 12 mm push-in) |
| Lab nozzle | 2.5 mm |
| Pressure limit | **below 10 bar**: thin the clay if the ram struggles |
| Displacement | 0.2513 mL per ram revolution ([Calibration](calibration)) |
| Control unit | StoneFlower Control Unit 3.0, 24 V |

The BIG ram is not in the StoneFlower v3 manual (it covers S and L); its values come from StoneFlower's online calculator.

### Steps per mm (`M92 E`)

For a printer that drives the ram through the logical STEP input, StoneFlower's formula is:

```
Ne = 3200 × (r / p) × (df / D)²
   = 3200 × (50 / 2.5) × (2.5 / 80)² = 62.5   →  M92 E62.5
```

`df` is a virtual filament diameter (2.5 mm, the calculator default). Through the motor connector instead (n = 16 microsteps) it is `800 × 2 × n × (r/p) × (df/D)² = 500`. **The plugin and the KUKA post never send `M92`**: the KUKA controls the extruder through the `S` value, so these numbers only matter if the extruder is run from a regular printer controller.

## Front-panel controls

| Control | Effect |
|---|---|
| **KIT / PRINTER switch** | KIT: the knobs drive the motors directly (priming, purging, tests). PRINTER: the unit follows the signal from the cell |
| **RETRACTION / FEED switch** and **Run** button | Manual feed or retract in KIT mode |
| **Extrusion speed** and **acceleration** knobs | Motor speed and ramp in KIT mode |
| **Auger / ram ratio pot** | 0.25, 0.5, 1, 2, 4: auger turns per ram turn |
| `S` value from the program | Extrusion rate while printing ([Spindle speed](settings-reference)) |

> ⚠ **Lab convention: ratio pot stays at `1`.** The [calibration](calibration) was measured at ratio 1. Other positions are valid but uncharacterized; log any change in the lab study log.

> 📷 _Close-up of the StoneFlower front panel showing the switches, knobs and the ratio pot at "1"._

## Firmware caveat

The StoneFlower v4 firmware (`control_v4_SPI_HighPower.ino`, March 2020) is publicly documented and treats the STP input as an **enable gate** — the actual extrusion rate is set by the front-panel pots, not by pulse counting. **The CCL unit does NOT run that firmware** — a flash dump showed something different, not yet reverse-engineered. If you're tuning extrusion behavior, treat the SPD→flow relationship as empirical, not theoretical, and rely on the [calibration curve](calibration) measured on this specific unit.

## In the plugin

- **Settings → Robot / Extruder → Spindle speed** becomes the `S` value at the start of the print. Use the [calibration](calibration) to turn a target flow into an `S` value.
- **`S1`** means *extruder off* (true zero flow, inside the calibration's dead zone). The post issues it 0.25 s before the path ends to allow for clay still flowing. See [G-code conventions](gcode-conventions).
- The plugin never sends `M92` or any other extruder-firmware command.

See also: [Calibration](calibration) for the empirical SPD→RPM curve and the workflow to recalibrate after firmware or hardware changes.
