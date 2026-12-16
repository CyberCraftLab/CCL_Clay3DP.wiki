# Materials

This page documents the clay-side parameters: presets, water % convention, and shrinkage compensation. Hardware-side calibration (SPD→flow, ratio pot) lives on the [Calibration](calibration) page.

## Clay presets

The plugin ships three presets (`Models/ClayPresets.cs`). Pick one with the chips in the panel or in **Settings → Clay Material → Preset**. A preset sets these fields; everything else stays as it was:

| Preset | Bead diameter | Max overhang | Min layer bond ratio | Density | Use for |
|---|---|---|---|---|---|
| **Porcelain** | 2.0 mm | 15° | 0.6 | 2.4 g/cm³ | Fine, smooth surfaces, small parts |
| **Stoneware** (default) | 3.0 mm | 20° | 0.5 | 2.2 g/cm³ | General purpose |
| **Earthenware** | 5.0 mm | 25° | 0.4 | 1.8 g/cm³ | Coarse textures, large parts |

Choose **Custom** to keep your own values; a preset overwrites them when you select it.

What each field does today:

- **Bead diameter** sets the wall thickness, the base-infill spacing (1.5 × bead), the bracing overlap and the Preview Clay bead. Layer height must not exceed it.
- **Max overhang** drives the **Clay** heatmap in [Analyze](04-analyze): red at 1.5 × this angle.
- **Min layer bond ratio** and **density** are stored with the preset but nothing in the current pipeline reads them.
- The preset also picks the Preview Clay render material (colour, roughness; Porcelain gets a little subsurface scattering for its translucency).

> 📷 _Three side-by-side photos of test prints in each clay type, showing the surface-finish difference._

## Water % convention

Water content is recorded as **% of dry clay mass, additive**:

```
6% water = 60 g water per 1 kg dry clay
```

This matches standard pottery practice. **Not** weight-percent of the wet mix (which would be 6% / (100% + 6%) ≈ 5.66%). The lab's mix recipes and the plugin's **Water %** field (Settings → Clay Material) both use it.

> ⚠ **Water %** is **recorded only**: it is saved with your settings but changes nothing in the toolpath, speeds or `S` value. That will follow once the [water % study](lab-studies#water-percent-study) gives a reliable curve.

## Shrinkage compensation

Clay shrinks during drying and firing. To land at a designed size, the plugin scales the input geometry **larger** by an inverse factor before slicing:

```
scale = 1 / (1 − pct / 100)
```

So a 12% shrinkage compensation scales geometry up by ~13.6%.

Turn it on in **Settings → Clay Material**: tick **Enable shrinkage compensation** and enter the total shrinkage in % (0–25).

### Design choices

| Choice | Picked |
|---|---|
| **Axis behavior** | Uniform XYZ — every axis scales equally |
| **Origin of scale** | Footprint centroid on Z=0 — keeps the bottom of the part on the build plate, only the top moves |
| **Drying vs firing** | Single combined % — not separated. The user enters one total shrinkage value. |

These were chosen as defaults from the offered alternatives (per-axis scaling, scale-about-center, separate drying/firing). Override in code if you need different behavior; rationale is captured in the lab's design notes.

### What scales, what doesn't

- The **geometry the slicer sees** is scaled (in-memory copy)
- The **source Rhino object** stays at design size — your model file is unchanged
- The **toolpath, skirt, build-volume preview, Print Position marker** all reflect the scaled geometry — what you see in Rhino is what the robot will print

The status line shows the applied scale, e.g. *"scaled +13.6% for 12.0% shrinkage compensation"*.

> 📷 _Rhino viewport showing a part with shrinkage compensation enabled — original ghost vs scaled solid, status line visible at the bottom._

### Build-volume implications

A scaled-up part may overflow the build volume even if the design-size part fits. The pre-slice build-volume check runs **after** shrinkage scaling, so the warning fires correctly. See [Pipeline 3 — Slice](03-slice) for the gate.

## Mix-recipe workflow (lab convention)

| Step | What |
|---|---|
| 1 | Weigh dry clay (g) |
| 2 | Compute water mass = `dry × (water% / 100)` |
| 3 | Add water, mix to homogeneity |
| 4 | Load ram, log batch ID + water % + clay supplier in the lab study log |
| 5 | Print test pattern (e.g. slump cone, vase tower) before committing to the real part |

The active study at this writing is the **water % study** at 6 / 8 / 10 / 12 %; see [Lab studies](lab-studies).
