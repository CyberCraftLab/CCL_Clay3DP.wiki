# 4. Analyze

After slicing, choose a channel under **02 Analyze** (**CLAY**, **ROBOT** or **BOTH**) and click **ANALYZE PRINTABILITY**. The plugin colours a copy of your part as a **green → yellow → red heatmap** on the layer `3DP::Heatmap`. Green prints easily; red is where trouble is likely. The rail marks **02** done.

The console also says how much is too steep, for example *"16% of the surface is steeper than 20°."* The flat bottom and top don't count. If nothing is too steep, no such line appears. This number always refers to your *Max overhang angle*, whichever channel you show.

Analyze is a check, not a gate: Send to RoboDK works whether or not you analyze first. Use it before you spend robot time on a new shape.

![The same vase analysed with the Clay, Robot and Both channels](uploads/screenshots/heatmap-three-channels.jpg)

*The demo vase with **Clay** (left), **Robot** (middle) and **Both** (right).*

## The three channels

| Channel | What it measures | Turns red when… |
|---|---|---|
| **CLAY** | How far each part of the surface leans away from vertical (overhang) | the overhang approaches **1.5 ×** *Max overhang angle* |
| **ROBOT** | How fast the robot wrist must rotate between neighbouring frames at the configured *Feed rate* | the wrist speed reaches *Max wrist vel.* |
| **BOTH** | The worse of the two at every point | either of the above |

How to read each channel:

- **Clay.** A perfectly vertical wall is fully green. The colour moves through yellow towards red as the wall leans out (or in). A wall leaning at exactly your *Max overhang angle* already shows **orange**, a deliberate early warning. In the example, the bulging belly and the flared neck of the vase are the risky zones.
- **Robot.** Fully green while the wrist turns at up to **half** of *Max wrist vel.*, red at the limit. On a vertical spiral like the vase it stays green, because the tool keeps the same orientation. Expect colour with **Spiral follows curve normal** turned on, or on tight corners at high feed rates.
- **Both.** Use it for a final go/no-go check.

## Reading the colours

| Colour | Means | What to do |
|---|---|---|
| 🟢 Green | Comfortably within limits | Nothing |
| 🟡 Yellow | Getting close | Watch this region in the RoboDK simulation and during the first print |
| 🟠 Orange / 🔴 Red | At or beyond the limit | Expect sagging (Clay) or jerky motion and wrist-limit stops (Robot). Change the geometry, slow down, or switch clay. |

The limits come from your Settings: **Clay Material → Max overhang angle**, and **Robot / Extruder → Max wrist vel.** and **Feed rate**. Change them and click **ANALYZE PRINTABILITY** again; the heatmap is not refreshed automatically.

## Typical uses

- **Pre-flight check:** find where a print will sag or where the wrist will twist, before you commit robot time.
- **Design loop:** change the geometry or material, slice, analyze, and watch the red zones shrink.
- **Communication:** show a non-CAD collaborator where a part will struggle, in plain red/yellow/green.

The heatmap is an extra object on `3DP::Heatmap`. Hide that layer to see the toolpath again. It is cleared on the next slice. [Run all](pipeline#run-all) analyzes too, and repeats the warning in its summary.

## Preview Clay

**PREVIEW CLAY** (bottom of the panel) is a visual check, separate from Analyze. It turns the toolpath into a 3D model of the printed beads, so you can see the finished part before printing:

- every toolpath curve becomes a tube with the bead's cross-section, with rounded joints,
- a clay-coloured render material for the active preset (Porcelain, Stoneware or Earthenware) is applied, so it reads as clay in **Rendered** display mode,
- when the layer height is smaller than the bead, the bead is drawn squashed. Its cross-section is an area-conserving ellipse (width = D² / layer height), like a real flattened bead.

Rhino first asks *"About to build the clay model preview from N toolpath curves… Continue?"* Dense parts can take a few seconds.

![Preview Clay in Rendered mode: the vase as printed beads, with the skirt](uploads/screenshots/preview-clay-rendered.png)

The preview goes on `3DP::Clay Model` and is cleared on the next slice.

> **Tip:** Preview Clay uses only toolpath layers that are **visible**. If you have hidden `3DP::Spiral Toolpath` (for example to look at the heatmap), show it again first. Otherwise only the skirt is built.

Next: [5. Send to RoboDK](05-send).
