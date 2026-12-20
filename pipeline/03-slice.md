# 3. Slice

Click **PICK GEOMETRY & SLICE** (panel step 01) and pick your part. The plugin then:

1. runs the [safety checks](#safety-checks),
2. moves the part to the origin ([details](01-pick-geometry#the-part-moves-to-the-origin)),
3. applies shrinkage compensation, if enabled,
4. cuts the part into horizontal contours, one per layer height,
5. turns them into a robot toolpath (spiral or layers), with a skirt in front,
6. bakes everything into Rhino layers under **`3DP::`**.

The console shows each stage and ends with the frame count, for example *"frames 20915"*. The rail marks **01** done and moves you on to **02 Analyze**.

![The vase after a spiral slice: toolpath inside the build-volume box, panel showing the step done](uploads/screenshots/slice-result-window.jpg)

*Taken with 1.3.0-alpha. The current panel shows more values under step 03 and no longer prints "issues".*

## Spiral slice (vase mode)

The default mode. The robot prints **one continuous spiral** that climbs the layer height in every turn, so there is no layer seam and no Z-hop. Use it for vases, pots, cylinders and any single-wall part.

![Close-up of the spiral toolpath (red), skirt (blue) and print-position axes at the origin](uploads/screenshots/spiral-toolpath-closeup.jpg)

With **Spiral follows curve normal** (Settings → Toolpath), the nozzle tilts to follow the surface instead of staying vertical. This is experimental: you get a warning when you switch it on, and you must check the wrist motion in [Analyze](04-analyze) (Robot channel) and in RoboDK.

## Layer slice

The robot prints **discrete flat layers**: one closed contour per layer, then a step up. Use it when you want structural bracing inside the wall.

### Outer Wall Bracing

With **Layer slice** plus **Outer Wall Bracing** (Settings → Toolpath), every layer gets an inner rib that zigzags between the outer wall and an inner offset line. That turns a single wall into a stiff, truss-like double wall. The robot prints **outer wall → bracing → next layer**.

![Layer slice with zigzag bracing on a cylinder](uploads/screenshots/bracing-layer-perspective.jpg)

Two settings shape the rib:

- **Bracing contact points (4–500)**: how many times per layer the rib touches the outer wall. You can count them in the top view. The example below uses 24.
- **Sinusoidal bracing**: off gives a sharp **zigzag**; on gives a smooth **cosine wave**. The sinusoidal rib has no sharp reversals, which is gentler on the robot.

![Top view of one layer: zigzag bracing (left) and sinusoidal bracing (right), 24 contact points each. Grey: outer wall, cyan: bracing, blue: skirt.](uploads/screenshots/bracing-zigzag-vs-sinusoidal.jpg)

*Top view of one layer: **zigzag** (left) and **sinusoidal** (right), 24 contact points each. Grey: outer wall. Cyan: bracing. Blue: skirt.*

The contact points sit **half a bead width inside** the wall's centre line. The bracing bead therefore overlaps the outer-wall bead by half its width, which bonds the two firmly (the lab calls it the "french kiss" overlap).

#### The two command-line questions

When you slice in this mode, Rhino stops twice on the command line:

1. **"Flip inward direction?"** Red arrows in the viewport show which side the rib will be built on. Press **Enter** (No) if the arrows point *into* the part, or answer **Yes** to flip them.
2. **"Inward offset distance (mm)"** sets how far the rib reaches in from the wall. Press **Enter** to accept the default of 10 mm, or type a value.

![The flip prompt with the red preview arrows](uploads/screenshots/bracing-flip-prompt.jpg)

> **Bracing needs ruled geometry**: cylinders, prisms, cones and straight extrusions. Free-form parts (curved in two directions, like the vase) are refused, because the rib would twist from layer to layer.

## The skirt (always on)

Every print starts with a **skirt**: one loop on the build plate, 15 mm outside the part's footprint (the blue circle in the screenshots). It:

- primes the extruder, so clay is flowing before the part starts,
- shows you on the plate exactly where the part will land,
- flows straight into the part with no lift in between. Skirt and part are sent to RoboDK as one continuous path.

## Base raft (optional)

Tick **Enable base (multi-layer raft)** in Settings → Toolpath to print a solid base under the part. It is 2–10 layers (default 3) of contour plus alternating ±45° cross-hatch infill, with lines spaced 1.5 × the bead diameter (about 67 % fill). The part body is lifted by the raft height. Use it for vase-style parts that would otherwise have an open bottom, or a narrow footprint that needs more grip.

## Shrinkage compensation (optional)

Clay shrinks when it dries and again when it is fired. With **Enable shrinkage compensation** and a **Total shrinkage %** (Settings → Clay Material), the part is scaled up by `1 / (1 − % / 100)` before slicing, about the centre of its footprint. The fired part then comes out at the size you modelled. Stoneware is typically 10–13 %. See [Materials](materials).

## What gets baked

| Layer | Content |
|---|---|
| `3DP::Spiral Toolpath` | The continuous spiral (Spiral mode) |
| `3DP::Spiral Points` | One point per robot frame (hidden helper) |
| `3DP::Outer Toolpath` | One outer-wall loop per layer (Layer mode) |
| `3DP::Bracing Toolpath` | The bracing rib per layer (Layer + Bracing) |
| `3DP::Bracing Vectors`, `…Inner Points`, `…Outer Points` | Bracing construction helpers (hidden) |
| `3DP::Base Contour`, `3DP::Base Infill` | The raft (if enabled) |
| `3DP::Skirt` | The skirt loop |
| `3DP::Build Volume` | A wireframe box showing the build volume |
| `3DP::Print Position` | RGB axes at the origin: the centre of the build plate |

Everything under `3DP::` belongs to the plugin and is **cleared and rebuilt on every slice**. Don't model on these layers.

## Safety checks

The slice refuses, or warns about, physically impossible jobs:

**Layer height > bead diameter.** A layer taller than the bead cannot bond to the one below. Settings already blocks **OK** for such values. If a slice starts with them anyway, for example after switching to a clay with a thinner bead, it is cancelled before anything changes.

![Layer height exceeds bead diameter popup](uploads/screenshots/popup-layer-height.png)

**Part larger than the build volume.** Before slicing, the part (after the move to the origin and shrinkage scaling) is checked against **Build Volume**. The popup lists which walls it passes and by how much.

- **Cancel** stops here, and nothing is sliced.
- **Continue anyway** slices so that you can inspect the result, but **Send to RoboDK stays blocked**.

![Build volume exceeded popup](uploads/screenshots/popup-build-volume.png)

**Toolpath larger than the build volume.** After slicing, the complete toolpath (skirt, base and part) is checked again. If it overflows, you get an information popup and **Send to RoboDK is blocked** until a later slice fits. Lower the shrinkage %, scale the part, or correct the build volume, then slice again. Overflows of up to 0.01 mm are ignored, because they are only rounding.

**Bracing on free-form geometry.** Refused with a popup before anything changes (see [Outer Wall Bracing](#outer-wall-bracing)).

Next: [4. Analyze](04-analyze).
