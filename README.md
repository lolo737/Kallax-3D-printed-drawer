# Kallax Drawer Insert

**A 3D-printable tool-chest of 20 drawers that slides into an IKEA Kallax cube.**

![Render of the insert in a Kallax-style shelf](img/render-in-kallax.png)

![Close-up of the drawer fronts](img/render-closeup.png)

*Computer renders in a nominal 330 mm cube. Not photos: none of it has been printed yet.*

## [⬇ Download the files (zip)](downloads/kallax_drawers.zip)

STL files for two printer sizes, the generator script and a README, about 1 MB.

---

![Pull handles extended on every other drawer](img/render-handles-extended.png)

![Colour options](img/colourways.png)

*Pull handles slide out about 14 mm. Colour is just your choice of filament.*

## At a glance

| | |
|---|---|
| Drawers | **20** (9 in the left column, 11 in the right) |
| Printed parts | **82** |
| Front | 327 × 327 mm, for a 330 mm Kallax cube |
| Depth | 240 mm (256 mm beds) or 200 mm (220 mm beds) |
| Filament | about 4 kg at 15% infill |
| Print time | roughly 80–120 hours (an estimate, not measured) |
| Price | **€15, STL files only** |

## What's in it

- **Trays** stack like slices, with a small rim and recess to line them up. Glue them with CA or epoxy.
- **Drawers** are one piece each and lift straight out. The smallest is about 22 mm tall; the bottom drawer in each column is a fifth of the cube's height (65.4 mm).
- **Pull handles** slide out about 14 mm and snap in with two flexing barbs. No screws.
- **Latch knobs** are round and quarter-turn. A flag swings into a notch in the tray above so the drawer can't slide. It's a latch, **not a security lock**.
- **Lids** finish the top of each column.

## Printing

| Setting | Value |
|---|---|
| Layer height | 0.2 mm, 0.4 mm nozzle |
| Walls / infill | 4 walls, 15% |
| Supports | none |
| Material | PLA for trays and drawers; PETG for handles and knobs (the barbs flex) |

Handles and knobs are exported in their print pose, so drop them on the bed as they are.

## Parts

| Part | Qty | Approx. each |
|---|---|---|
| Trays | 20 | 2–4 h |
| Drawers | 20 | 2–4 h |
| Pull handles | 20 | about 20 min |
| Latch knobs | 20 | about 20 min |
| Lids | 2 | about 1.5 h |

## Before you print

This is a first version. The geometry has been checked for collisions on the computer, but nobody has printed it yet. **Test-print one bay first** (tray, drawer, handle, knob): the handle barbs and the latch fit are the parts most likely to need tweaking. Also measure your Kallax. The design assumes a 330 × 330 mm opening, and IKEA tolerances vary by a millimetre or two.

The whole model is generated from a short Python script, included in the zip, so sizes can be changed for a different cube or printer bed.

## Website

The project page is in `index.html` and can be served with GitHub Pages (Settings → Pages → `main` / root).

---

Designed by Niall O'Hara. IKEA and Kallax are trademarks of their owners; this project is not affiliated with or endorsed by IKEA.
