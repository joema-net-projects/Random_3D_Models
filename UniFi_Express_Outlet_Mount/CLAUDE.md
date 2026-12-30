# UniFi Express Outlet Mount: design details

Background for changing or re-exporting this model. The [README](README.md) covers what it is, printing, assembly and safety.

## Status

- Never printed or tested. Every strength and fit figure here is a calculation.
- The adapter's sizes are estimates from photos. Measure it before printing the mount or clamp.
- This sits beside live mains contacts. Don't call it safe, and keep the README's warnings when editing.

## Source

The model was made in a 3D Builds artifact on claude.ai, written in Partdown (text-based CAD). **The source is not in this repo**, only the exports. The links open only for the owner.

- Full mount: https://claude.ai/artifact/CmpaDHTihKB6bNywE4oLf5
- Fit test: https://claude.ai/artifact/WYfuMCdFdUvvSpr454s4Tz

To change a size, edit the artifact and export every file again. Don't scale the STLs: that changes the peg, thread and clearances too.

## Parts

| STL in `parts/` | Name in the 3MF | Job |
|---|---|---|
| `mount.stl` | Upright outlet mount | Back plate, two side triangles, tray and cable spool, in one piece |
| `front-bar.stl` | Drop bar | Swings up in front of the UX to stop it falling forward |
| `clamp-bridge.stl` | Clamp bridge | Spans the triangles' windows and holds the thread |
| `clamp-screw.stl` | Clamp screw | 3 mm pitch |
| `clamp-wings.stl` | Wings | Hand grip, 60 mm across, with a slip clutch that clicks |
| `clamp-pad.stl` | Clamp pad | Flat bar that spreads the squeeze over the adapter's face |
| `ground-peg.stl` | Ground-hole peg | Goes in the free socket's ground hole |

## Main sizes

| Parameter | Value | Notes |
|---|---|---|
| `blade_to_top` | 11.2 mm | Blades' middle to the adapter's top. Estimate, about ±1. Accepts 9 to 14. |
| `adapter_w` | 36 mm | Estimate, about ±1. Changes both the mount and the bridge. |
| `adapter_d` | 32 mm | Estimate, about ±3. The screw takes up 29 to 35. |
| Adapter height | 54.4 mm | Estimate, about ±2 |
| `ring_t` | 1.5 mm | Layer between the adapter and the outlet. It shortens the blades' reach by the same amount. |
| `back_t` | 5 mm | Back plate. 2.8 mm is left behind the peg's recess. |
| `arm_t` | 5 mm | Triangles. Thicker around the bridge's seat. |
| Peg | 4.7 mm dia., 17 mm reach | In a 5.6 mm hole. Don't make it thicker. |
| Spool core | 28 mm | Holds 2 m of 4 mm cable |
| Bridge middle | 27 mm wide | Any wider and the clamp can't be fitted |

Outlet geometry is the standard US duplex: sockets 38.1 mm apart, ground hole 11.9 mm below the slots' middle.

## Why it is this way

- **Peg only:** the owner chose the ground-hole peg over a cover-plate screw. The plug carries the load, and the peg steadies it.
- **UX upright and able to tip out:** a tugged cable should pull the UX out, not lever the plug. The simulated tip-out force at the USB-C port is about 1.8 to 2.5 N.
- **Screw clamp with a flat bar:** it adjusts to the adapter's real depth without pressing on one point.
- **Wings that slip:** they limit the squeeze, estimated at 6 to 27 N and typically about 12 N. The clamp was tested at 30 N.
- **Open trusses:** stress maps for the loads below showed where plastic was idle. The set went from about 166 g to 115 g.
- **ABS-GF:** the owner's choice. Ordinary ABS-GF has no V-0 rating and burns. V-0 ABS or PC at 1.5 mm or thinner is still the advice for a mount left plugged in, and the strength checks would need rerunning for it.

## Don't change without rechecking

- The plate over the upper socket's live slots, and the window's gap around the blades (about 2.9 mm)
- The peg's diameter and its non-conductive material
- The bridge's outline and the triangles' windows. The tightest gap on the way in is about 0.28 mm.
- The bar, tray lip and cups, which set the tip-out force
- The wings' 1.6 mm springs, which set the squeeze

## Estimated strength

ABS-GF, 100% infill. Hanging and clamp loads allow for 10 years at 45 °C.

| Load | Safety factor | Target |
|---|---|---|
| Hanging, 10 N | 13.0 (0.14 mm sag) | 3 |
| Clamp squeeze on the mount, 30 N | 4.7 | 2 |
| Clamp squeeze on the bridge, 30 N | 3.3 (rough) | 2 |
| Pull to unplug, 68 N | 3.3 (rough) | 2 |
| Push in, 68 N | 6.5 | 2 |
| 3 kg on the tray | 13.2 | 2 |
| Knock at the top, 20 N back and 7 N sideways | 2.1 | 2 |
| Tug at the UX, 12 N | 12.2 | 2 |
| Winding the cable, about 11 N | 2.6 | 2 |

**Known shortfalls**

- With plain-ABS figures, the clamp squeeze gives 1.78 on the mount and about 1.35 on the bridge. Both miss the target of 2.
- Pulling on only one triangle gives about 1.8.
- With the UX off, about 5 kg on the top frame may break it, and about 2 kg outward there could pull the plug partly out.
- The adapter may run hotter than the 45 °C used here (a rough estimate is 65 °C), so the clamp may loosen sooner.

**Not checked:** a real print, the adapter's real size, heat, long-term thread wear and the pad's strength.

**What limits going lighter:** the knock at the top sizes the back frame, and winding the cable sizes the spool's straps.

## Fit test

It keeps the fitting surfaces but uses 3 walls and 20% infill on the mount and frame, and an older bridge shape. Its spool is weak: a 10 N knock gives only about 1.5. There is no warning on the part itself, so the file names and README carry it. Keep both.

## Files

- 3MF files carry each part's walls, infill and layer height. STL files don't, so the README's table must match the 3MF.
- The STL and 3MF exports are in mm, in print orientation, and fit a 256 × 256 mm bed.
- `images/install-and-remove.gif` was rendered from the model. The clamp follows the path checked for a 32 mm deep adapter. The cable is only illustrative.
- After any change, export all the files again and update the README, this file and the GIF together.
