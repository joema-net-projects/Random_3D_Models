# UniFi Express Outlet Mount

A wall-outlet mount for a Ubiquiti [UniFi Express (UX)](https://store.ui.com/us/en/products/ux). It clamps onto the UX's own USB-C power adapter, holds the UX upright above it, and stores the spare cable on a spool underneath. A plastic peg in the free socket's ground hole helps steady it.

It's for using the UX as a mesh point that needs only power: no shelf, no wall screws and no loose cable.

> **Status:** not printed or tested yet. The adapter's sizes are estimates from photos, so measure yours and print the fit test first.

![Animation of the mount being installed on an outlet, then removed](images/install-and-remove.gif)

*Rendered from the 3D model, not a real print.*

## What it fits

- UniFi Express, 98 × 98 × 30 mm, with the USB-C adapter and 2 m cable from its box
- US duplex outlet with the ground holes facing down, adapter in the lower socket
- Adapter of about 36 mm wide, 54 mm tall and 29 to 35 mm deep, with its blades centered about 11 mm below its top

Assembled, it is about 108 mm wide and 227 mm tall, sticks out about 62 mm, and needs about 126 mm clear below the outlet's middle.

## Files

| File | Use |
|---|---|
| [unifi-express-mount-one-plate.3mf](unifi-express-mount-one-plate.3mf) | All seven parts on one plate, with wall and infill settings. **Use this one.** |
| [unifi-express-mount-one-plate.stl](unifi-express-mount-one-plate.stl) | Same plate, shapes only |
| [parts/](parts/) | One STL per part, for reprints |
| [fit-tests/](fit-tests/) | Lighter version in two plates, for test fitting with the breaker off only. Plate 1 has a small frame that checks the adapter and clamp. Plate 2 has the light mount, bar and peg. Use the 3MFs, since the table below is only for the full mount. |
| [CLAUDE.md](CLAUDE.md) | Design details for changing the model: sizes, reasons, strength estimates and known limits |

STL files carry no print settings, so set the ones below yourself.

> **The fit-test version is never for leaving on a live outlet.** It looks and fits like the full mount and has no marking on it, so write "TEST ONLY, POWER OFF" on it and throw it away after testing.

## Printing

- 0.4 mm nozzle (hardened steel for ABS-GF), no supports, parts kept in the orientation supplied

| Part | Walls | Infill | Layer |
|---|---|---|---|
| Mount | 6 | 100% | 0.20 mm |
| Front bar | 4 | 40% | 0.20 mm |
| Clamp bridge, pad | 5 | 100% | 0.20 mm |
| Clamp wings | 5 | 100% | 0.16 mm |
| Clamp screw, ground peg | 5 | 100% | 0.12 mm |

- 256 × 256 mm bed, enclosed printer
- About 115 g in ABS-GF. The fit test takes about 101 g for both plates.
- The files are set for ABS-GF, which **burns**. For a mount that stays plugged in, use a non-conductive ABS or PC rated UL 94 V-0 at 1.5 mm or thinner, and repeat the fit checks. Don't use PLA or PETG.
- Never use carbon-filled or metal-filled filament for any version, because it can conduct electricity.

## Assembly

Turn the breaker off first, and check with a tester or lamp that the outlet is dead.

1. Thread the screw into the bridge from the front, snap on the wings, and hook the pad onto the back of the bridge. Wind the screw all the way back.
2. Wind the cable on the spool and seat the adapter in the mount, with its back flat against the frame.
3. Fit the clamp from the front: turn it about 17°, slide one end into its triangle's window, swing the other end in, then center it.
4. Tighten the wings by hand until they click. Never use pliers.
5. Push the adapter into the lower socket by pressing on the two triangles. Press the peg into the upper socket's **ground hole only**.
6. Lower the front bar, set the UX in the tray, raise the bar and plug in the USB-C cable.

Before turning the power on, check that the plug is fully seated and firm, with no blade showing. Pull straight down with about 3 kg. If the plug moves, don't use the mount.

## Removal

Turn the breaker off first.

1. Unplug the USB-C cable, lower the bar and lift the UX out.
2. Pull the peg out by its finger notches.
3. Hold both triangles and pull the mount straight out. Never pull on the top frame, spool or wings.
4. To free the adapter, wind the screw all the way back and take the clamp out the way it went in.

## Good to know

- The UX is meant to tip out if its cable is tugged, instead of levering the plug from the wall.
- Don't hang anything on the spool, wings or top frame.
- Check now and then that the plug is firm, the clamp is snug and the adapter isn't hot. Stop using it if not.
- Keep it away from curtains and bedding, and out of small children's reach.
- Strength was only estimated by simulation, and one stricter check of the clamp fell short. See [CLAUDE.md](CLAUDE.md).
- Have someone qualified, such as an electrician, check the design before relying on it.
