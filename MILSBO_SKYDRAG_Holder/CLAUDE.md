# MILSBO SKYDRAG Holder: design details

Technical notes for changing this model. The [README](README.md) covers what it is and how to use it. Keep that one short and put details here.

## Requirements

- Glass shelf 4.2 mm thick. SKYDRAG bar measured at 18.25 mm square (IKEA lists 1.8 × 1.8 cm).
- Light at 45°, shining down and into the cabinet.
- **The clip's closed end must be the part furthest toward the door.** The light holder stays behind it.
- Prints on its side with no supports.
- The top arm should reach onto the glass as little as possible. Add width instead of length.
- The print is smooth, so it needs adhesive on the glass. Don't describe it as holding by grip.

## Which file is which

| Version | Source | Print file |
|---|---|---|
| v4 Inset, **main** | `source/v4-inset.FCStd` | `milsbo-skydrag-holder.stl`, and six copies in the `.3mf` |
| v5 Wide | `source/v5-wide.FCStd` | `milsbo-skydrag-holder-wide.stl` |
| v1 to v3 | `source/v1…v3` | `earlier-versions/` |
| Original | `source/v0-original-sketch.FCStd` | none (13 loose boxes, not printable) |

The `.3mf` is a Bambu Studio project (X2D, ABS-GF, 0.20 mm layers, 5 walls, 100% concentric infill). Its Bambu account ID was blanked. Bambu Studio writes it again on save, so clear `DesignerUserId` in `3D/3dmodel.model` before committing a new one.

## Coordinates (v3 to v5)

- X runs toward the door, Z is up, Y is the width along the shelf edge. Y = 0 is the print-bed side.
- Bottom arm: Z = 0 to 3. Glass slot: Z = 3 to 7.5. Top arm: Z = 7.5 to 10.5.
- In v4 and v5 the clip's outer face is at X = 38 and the slot ends at X = 35. The light holder reaches X = 34.64, so it is set back 3.36 mm.
- The bar's center is at X = 17.1, about 18 mm in from the glass edge.
- v1 and v2 are the other way round: closed end at X = 0, light facing the door.
- STLs are rotated +90° about X, so model Y becomes print height.

## Parameters

All sizes are in the `Params` sheet (mm).

| Parameter | v4 | v5 | Meaning |
|---|---|---|---|
| `glass_thickness` + `glass_clearance` | 4.2 + 0.3 | same | Glass slot, 4.5 |
| `led_size` + `led_clearance` | 18.25 + 0.4 | same | Light channel, 18.65 |
| `width` | 17 | 26 | Width along the shelf edge |
| `wall` | 3 | 3 | Clip plate thickness |
| `clip_back` | 38 | 38 | X of the clip's outer face |
| `arm_len` | 35 | 35 | Bottom arm length (both arms in v4) |
| `top_len` | – | 28 | Top arm length |
| `front_pad`, `pad_len` | 2, 17 | same | Extra thickness under the bottom arm, and where it ends |
| `back_plate` | 4 | 4 | 45° plate thickness |
| `led_wall` | 3 | 3 | Channel wall thickness |
| `lip_thick`, `lip_over` | 2, 1.5 | same | Lips that hold the bar in |
| `u0`, `v0` | 12.73, 8.49 | same | Channel position in the 45° sketch |
| `web_thick`, `web_reach` | 2, 25 | same | Triangle thickness, and the X where it ends |

- Reach onto the glass is the arm length minus `wall`: 32 mm in v4, 25 mm in v5.
- For more setback from the door, raise `clip_back` and `arm_len` by the same amount, plus `top_len` in v5. More setback means more stress.

Feature order: `GlassClip` → `LEDChannel` → five fillets → `TriangleWeb` → `Fillet_WebRoot` → `Fillet_SideEdges`. Fillet sizes are fixed in the features: 3 mm roots, 1.5 outer corners, 1 triangle root, 0.9 arm tips, 0.7 lips, 0.6 side edges, 0.4 inside corners. After a parameter change, check that no feature shows an error.

## Things that went wrong before

- **Inside corners must stay small.** The bar and glass have square edges, so keep those fillets at 0.4 mm.
- **Triangle flush with Y = 0.** Centered, it would print 7.5 mm above the bed and need supports. Offsetting it also broke `Fillet_WebRoot`.
- **`web_reach` = 25.** On v3, 33 gave a 22 MPa hot spot by the clip corner and 29 gave 18 MPa, against 13 MPa at 25. On v4, 28 gave 18 MPa against 16 MPa.
- **Top arm length.** It bears on the glass from about 13 to 23 mm in from the edge. Much shorter than v5's 25 mm and the holder starts to tip.

## Stress simulation

Results are in the README table and [images/stress-maps.png](images/stress-maps.png).

- CalculiX with second-order tetrahedra meshed by Netgen. Linear, solid PETG: E = 2000 MPa, Poisson's ratio 0.38.
- Load: 1 kg (9.81 N) per holder, on the lower channel wall and both lips. No weight for the holder itself.
- The glass can only push: nodes that pulled on it were released step by step until settled. v1 had not fully settled, so its sag is approximate.
- The 0.6 mm side roundings were left out to keep the mesh small.
- Two mesh sizes agreed within 3% on v1 and v5. A hand calculation for v1 gave about 23 MPa.
- The peak is always at the inside corners of the clip's closed end. Stress scales with weight, and roughly with 1 / `width`.
- Load limits (0.6 kg for v4, 1 kg for v5) assume about 10 MPa for long-term load in PETG, which is a rule of thumb.

Not covered: ABS-GF, heat, knocks, layer bonding, adhesive strength, or a real load test.

## Before replacing a print file

1. The solid is valid, in one piece, and the STL is watertight.
2. An 18.25 mm bar and 4.2 mm glass fit without overlap. An 18.7 mm bar and 4.6 mm glass should clash.
3. Nothing below the clip reaches past `clip_back`, including with the light sagging.
4. No overhangs apart from the 0.6 mm rounding at the bed.
5. Rerun the stress check if the clip, triangle or setback changed.
6. Update the README table, this file and the images.

On the PC this was made on, FreeCAD 26.3's `gmsh.exe` failed to start (error 0xC0000139), so use Netgen there.
