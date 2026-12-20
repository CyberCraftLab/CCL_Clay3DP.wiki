# 1. Pick geometry

You don't pick in a separate step. Click **PICK GEOMETRY & SLICE** (panel step 01). Rhino asks you to *"Select geometry for spiral slicing"*, and the slice runs as soon as you click an object. If you **select the part first** and then press the button, it is used straight away.

![A part selected in Rhino, ready to slice](uploads/screenshots/pick-geometry-selected.jpg)

## What you can pick

| Object | Notes |
|---|---|
| **Polysurface / solid (Brep)** | The normal case. Revolves, extrusions, lofts and boolean results all work. |
| **Surface** | Treated as a one-face polysurface. An open-ended tube (like the vase above) is fine. |
| **Mesh** | Imported STL/OBJ parts. They are sliced directly; no conversion is needed. |

Pick **one** object. SubD, curves, points and blocks are not accepted; convert a SubD with `_ToNURBS` or `_ToMesh` first.

## Model it so it prints

The slicer cuts your part with horizontal planes, one per layer. Each cut must give **one closed loop**:

- **The wall must be closed around the Z axis** at every height. Open sheets or gaps give open contours, and the spiral can't close the loop.
- **No overhanging islands.** Every layer has to sit on the one below. Use [Analyze](04-analyze) to check how steep your overhangs are.
- **One wall, not two.** For spiral (vase) mode, model the *outer* surface of the pot, not a thick solid with an inner wall. The toolpath follows the outer contour, and the bead diameter gives the wall its thickness.
- **Flat bottom on the build plate.** The lowest point of the part becomes Z = 0.
- **Units: millimetres.** All settings are in mm.

## The part moves to the origin

When the slice starts, the plugin **moves your selected object** so that the centre of its bounding-box footprint sits on the world origin (0, 0, 0). This is the same convention as PrusaSlicer or Cura: the toolpath, skirt, build-volume box and print-position marker all share one reference point, and that point is the centre of the build plate on the robot.

- It moves **your actual object**, not a copy, so you see the part jump in the viewport.
- The console reports the distance, for example *"Geometry translated 72.1 mm to origin for printing"*.
- **`Ctrl+Z` undoes the move.**
- Slicing the same object again doesn't move it again (*"Geometry already at origin"*).

![After Slice: the vase has moved to the origin inside the build-volume box, with the toolpath baked](uploads/screenshots/slice-result-window.jpg)

## Edit, and the slice follows

After the first slice, the plugin watches the source object. If you **move, rotate or scale it** (including with the Gumball), the slice re-runs automatically. A continuous Gumball drag is merged into one re-slice about half a second after you let go.

The exception is **Layer slice with Outer Wall Bracing**. That mode asks questions on the command line, so after an edit you click **PICK GEOMETRY & SLICE** again yourself. Until you do, Send refuses the old toolpath.

Next: [2. Review Settings](02-settings).
