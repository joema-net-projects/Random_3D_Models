# Vent Diverter: design notes

Background for changing this model. [README.md](README.md) covers what it is, printing and assembly; keep it short and put detail here.

## Status

- Fit test v1 (PLA): printed. Magnets and joints landed on the vent's fins; keys and joint were loose.
- Fit test 2 (PLA): printed. Fits. Top key loose, bottom key fine, joint slightly loose but acceptable.
- Full diverter: test-sliced only. Update this and the README once it has been printed and used.

## Source

- The editable design is a private 3D Builds artifact that only its owner can open: <https://claude.ai/artifact/KqbU4PuSeDrBoNfoV4ayPP>. The fit test is <https://claude.ai/artifact/Bve555mPrdN2pkaCDNsc6Z>.
- This folder holds exports only. Change the design there, export again, then update the files here. Don't edit the meshes.
- The fit test's design still has the earlier key and joint sizes.

## The vent and its surroundings

Sizes came from a photo and the owner's measurements. X is left/right from the vent's middle, Z is up from its middle, and the room is toward -Y.

- Plate 11 × 5 in, steel, bezel modelled as 0.875 in. One screw each side at mid height.
- Slider 2 in tall on the right bezel, between the vent and the right screw. It starts about 4.65 in right of the middle, so the diverter stops at 4.5 in.
- The fins stand slightly proud of the plate. How far was never measured.
- The fan is about 3 in above the vent. Its side ends about 1 in left of the vent's middle. Air should leave the scoop to the left, into its slots.
- An object at the left end stands within about 3 in of the vent, so the cover is shallow there.
- Not known: whether this vent also blows heat.

## Main sizes

| Feature | Value | Why |
|---|---|---|
| Walls | 1.6 mm | 1.2 mm saves about 20% but the flat sides flex and may buzz; the owner chose 1.6 |
| Rims | 14 mm wide, 4.6 mm thick, 5 mm outside the vent opening | Keeps magnets and joints off the fins |
| Left rim | 6 mm | 9 mm would have sat about 3 mm onto the fins |
| Duct depth | 3 in, falling to 7 mm at the left end | Clears the object on the left |
| Right front corner | cut back 32 mm | Finger room for the slider |
| Scoop's lowest point | 2.5 in above the plate | Owner's requirement |
| Chimney's back | set in 2 mm from the plate | The scoop's back would otherwise reach behind the plate and push the magnets off |
| Hood lean | 48° at most | Prints without supports |

## Fits

| Joint | Value | Result |
|---|---|---|
| Magnet pocket for 10 × 3 mm | 10.2 × 3.1 mm | Right on the first PLA test |
| Scoop on chimney | 0.15 mm gap per side, plus three ribs pressing about 0.2 mm | 0.25 mm had play and 0.15 mm was slightly loose; the ribs are untested |
| Key pocket | 0.12 mm larger per side than the test key | 0.3 mm was loose; 0.12 mm was loose on top and fine below |
| Keys, 1 / 2 / 3 holes | 0.06 / 0.12 / 0.18 mm larger per side than the test key | Untested. The 3-hole key is slightly larger than its pocket |
| Key thickness | 2.7 mm in a 3 mm pocket | Never holds the rims off the plate |

The key pockets print in a different orientation on the real parts than on the fit test, so their fit may differ. ABS-GF is stiffer than PLA and shrinks more, so recheck the fits after the first ABS-GF print.

## Print orientation

- Duct: chimney end on the bed. Scoop: skirt on the bed. Left cover: the face that meets the duct on the bed.
- All three passed an overhang check without supports.
- Test slices for the X2D with a 0.4 mm nozzle: ABS-GF with a brim, about 6 h 33 min and 189 g; PETG without one, about 5 h 46 min and 217 g.
- `vent-diverter-X2D-ABS-GF.3mf` is a native Bambu Studio project. Bambu Studio may load only the shapes from the generic 3MF and ignore its settings.
- The STL is one object, so its keys follow the global infill instead of printing solid.

## Estimates, not measurements

- Airflow is from a rough simulation, best for comparing versions: roughly 35–40 Pa at 60 CFM, about a third of the air from the left half, leaving the scoop about 40° above horizontal.
- 1 mm of foam under the rims would leave roughly 40% of the magnets' hold, and 2 mm roughly 20%. Seal leaks from the outside instead.
- Not checked: strength, noise, long-term heat, and hold if the diverter is knocked.

## Rules for changes

- Keep everything that touches the plate off the fins, and the slider reachable.
- Keep the scoop's lowest point 2.5 in above the plate, unless the owner says otherwise.
- After changing a fit, print a small test before the full plate.
- Keep the whole model on one 256 × 256 mm plate where it fits.
- Don't describe the design as safe or proven until it has been checked and used.
