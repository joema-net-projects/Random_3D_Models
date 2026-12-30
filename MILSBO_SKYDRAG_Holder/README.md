# MILSBO SKYDRAG Holder

A clip that hangs an [IKEA SKYDRAG](https://www.ikea.com/lv/en/p/skydrag-led-wrktp-ward-lghtng-strp-w-sensor-dimmable-white-60529376/) LED bar under the front edge of a glass shelf in an [IKEA MILSBO](https://www.ikea.com/us/en/p/milsbo-glass-door-cabinet-white-00396416) glass-door cabinet. The bar slides in at 45°, so the light shines down and toward the back of the cabinet.

It's for lighting the cabinet without drilling. The print is smooth and the slot is a loose fit, so **it needs adhesive to stay on the glass**. The light sits 3.4 mm behind the front of the clip, to stay clear of the door.

> **Note:** the load limits below come from a simulation, not a load test.

## What it fits

- Glass 4.2 mm thick (the slot is 4.5 mm)
- SKYDRAG light bar, measured at 18.25 × 18.25 mm (the channel is 18.65 mm)
- A door with more than 3 mm of space in front of the shelf edge, because the clip wraps around it

## Files

| File | Use |
|---|---|
| [milsbo-skydrag-holder-x6-X2D-ABS-GF.3mf](milsbo-skydrag-holder-x6-X2D-ABS-GF.3mf) | Bambu Studio project for the X2D in ABS-GF: six holders, with settings included |
| [milsbo-skydrag-holder.stl](milsbo-skydrag-holder.stl) | The same holder, one copy, for other printers |
| [milsbo-skydrag-holder-wide.stl](milsbo-skydrag-holder-wide.stl) | 26 mm wide instead of 17 mm. Stronger, and reaches 25 mm onto the glass instead of 32 mm. |
| [source/](source/) | FreeCAD files for every version. From v1 on, sizes and clearances are in the `Params` sheet. |
| [earlier-versions/](earlier-versions/) | STLs of v1 to v3, kept for reference |
| [images/](images/) | Pictures and stress maps |
| [CLAUDE.md](CLAUDE.md) | Design details for changing the model: parameters, checks and simulation setup |

## Printing

- 0.4 mm nozzle (hardened steel for ABS-GF), 0.20 mm layers, 5 walls, 100% infill
- No supports. Keep it on its side, as supplied.
- ABS-GF or PETG. Avoid PLA, since the light can get warm.
- Print the first 3 to 4 mm as a quick fit test.

## Use

1. Test the fit dry: push the clips onto the front edge of the shelf, with the closed end facing the door and the light channel underneath. Close the door slowly to check that it clears.
2. Clean the glass, then fix each clip to it with adhesive inside the slot, such as thin double-sided tape or a glue that suits both glass and your filament. The slot has only about 0.3 mm to spare, so keep it thin. Line the channels up and let it set.
3. Slide the LED bar through the channels from the side. Only friction stops it sliding sideways.

For long-term use, keep to about 0.6 kg per holder, or 1 kg for the wide one. These are estimates for solid PETG.

## How it got here

![Side view of each version on the shelf, with the light bar and the door](images/iterations.png)

| Version | What changed | Peak stress | Sag at the light | Plastic |
|---|---|---|---|---|
| Original | First sketch, made of separate boxes. The channel was 0.04 mm too small for the bar, and the lips weren't attached. | – | – | – |
| v1 Refined | One smooth part with real clearances. The triangle moved to one side so it prints without supports. | 23 MPa | 3.7 mm | 8.8 cm³ |
| v2 Reinforced | Clip walls went from 2 to 3 mm, and the idle back arm was cut from 65 to 45 mm. | 13 MPa | 1.1 mm | 9.3 cm³ |
| v3 Flipped | Clip turned around, so the light shines into the cabinet instead of at the door. | 13 MPa | 1.7 mm | 8.2 cm³ |
| **v4 Inset (main)** | Light moved 3 mm further back from the door. | 16 MPa | 2.3 mm | 8.5 cm³ |
| v5 Wide | 26 mm wide instead of 17 mm, which allowed a shorter top arm. | 10 MPa | 1.5 mm | 12.5 cm³ |

![Stress maps of v1 to v5 on one color scale](images/stress-maps.png)

The stress maps showed where to add plastic (the closed end of the clip) and where to remove it (the back arm and the tip of the top arm). They assume solid PETG at room temperature with 1 kg hanging from each holder, which is more than a whole SKYDRAG weighs. Stress scales with weight. The v1 sag is approximate.

Side-by-side stress maps and print previews are in [images/details/](images/details/).
