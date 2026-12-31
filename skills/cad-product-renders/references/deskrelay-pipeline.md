# DeskRelay M01 rendering implementation

Reference details behind `hardware/RevB/enclosure/src/build.py` and `render.py`. Use as a worked example; adapt coordinates and text to each design.

## Data inputs

- Board: official LCEDA STEP export `hardware/RevB/outputs/pcb/DeskRelay-RevB-3D.step` (80 solids, x≈0.013..96.0, y≈0.013..80.0, z≈-1.9..33.2).
- Display: Waveshare 2inch LCD Module official STEP; outer 58 × 35 × 10 mm, hole spacing 53 × 30 mm, active area 40.80 × 30.60 mm. Imported, rotated 180° around Z (connector to left), translated so active centre is at (36,57) and glass top at z=25.9; only solids with Volume > 100 kept (removes factory standoffs/screws).
- DevKit: Espressif v1.1 outline 25.40 × 62.74 mm, approximate stack height 12.64 mm, shield top 17.84, USB ends ~x=99.3. Simplified blocks used as reference.
- Coordinate system: PCB lower face z=0, +X toward dual Micro-B, +Y away from front, mm.
- M01 envelope: x=-5..103, y=-5..85, floor z=-6.4, panel z=28.6, seam z=19.4, underside=26.2; 108×90×35 body, total ~50.7 with 24 mm knob and 1.3 mm feet.

## Render manifest (mesh/scene.json)

Written by `build.py`; each key is a mesh basename plus:

```json
{"bb": [xmin, ymin, zmin, xmax, ymax, zmax], "color": "ivory", "group": 4, "print": true}
```

Groups: 0 tray/base + feet/bolts; 1 board + DevKit + LCD standoffs grid; 2 display module and its screws; 3 keys; 4 cover/mask/printed labels; 5 dial. `print` marks the seven self-designed parts; references get `print:false`. Print STLs are separately transformed (rotate upright, centre XY, base z=0); render meshes stay in assembly coordinates.

Reference STL export tolerances: real parts `.025` linear / `.10` angular; references `.055` / `.24`. All real parts checked `shape.isValid()`, `len(Solids())==1`, `is_volume`, `is_watertight`, one split component.

## Checks

- `checks.json` stores volume/bbox per part, input SHA-256 for PCB and display STEP, screen active centre, collision list and notes.
- Collision: bbox early exit; otherwise `abs(a.intersect(b).Volume())` > 0.001 mm³ flag; check part-part, part-reference, board vs screws, LCD vs screws, LCD vs board, key-down (-0.55 mm) vs cover, dial-down (-0.9 mm) vs cover, plug envelopes in USB opening. Final STEP re-import asserts 7 solids and valid.
- Do not modify render data to make checks pass; adjust parameters and regenerate.

## Materials & rendered details

- Palette keys used: ivory `EEE9DA` r.40 metal.06; slate `303C45` r.42 metal.11; orange `FF5A18` r.34 metal.07; metal `404B51` r.27 metal.76; steel `AFB5BA` r.27 metal.83; gold `DFA04A` r.32 metal.59; rubber `161B1D` r.67; black `10161B` r.29 metal.16; pcb `155850` r.37; dev `1A292F`; lcdbody `12191D`; ink `25343C`; muted `59656A`; white `F7F2E4`; floor `AEB6B9` (usb shot `919C9F`) r.74.
- Grain on moulded parts: Noise scale 9, detail 2, Bump distance .023, strength .27.
- Screens: emissive plane at (36,57,25.863) size 40.8×30.6, `src/lcd.png` as Image Texture, Closest interpolation, Emission Strength 1.5, Specular IOR Level .06, base `0B151E`.
- Surface legends in 3D: brand 'DeskRelay' at (82.8,40.5,28.622), height 4.05; `DR / 01` at (82,76.45), Mono 2.26; button words at x=48/62/76, y=23, height 2.14; timing words at x=62/76 y=4.52 Mono 2.1; dial ticks around (24,22.25): 12° increments, radii 13.72→15.85 major / 14.92 minor, ink/muted, z=28.62; 'SELECT' y=3.2 height 2.2. Key icons drawn as white POLY curves at z=31.22 with bevel .48-.63. Knob indicator line orange at z=42.69.
- Prints are visual only; physical artwork is generated separately as `cad/legends.svg`.

## Lights and world

World background RGB (.73,.81,.98) strength .42.
Area lights (location, width, height, power, RGB):
1. (-65,-40,190), 140×110, 365000, (1,.93,.83)
2. (198,80,125), 80×160, 190000, (.80,.91,1)
3. (16,195,155), 140×35, 305000, (1,.97,.93)
4. (52,-165,50), 75×150, 62000, (.81,.86,1)
Exploded adds (-55,4,359) 160×108 430000 warm, and (186,-26,288) 100×180 175000 cool. Lights aim at (48,40,30) mm; floor at z=-7.71.

## Camera presets and shots

All orthographic; render size height = width×0.8 except exploded ×1.44. Cycles samples and width:

| shot | width×height | samples | target | camera offset | ortho_scale |
|---|---:|---:|---|---|---:|
| hero | 1920×1536 | 15 | (49,40,14) | (110,-184,231) | 178 |
| top | 1600×1280 | 10 | (49,40,18) | (0,0,260) | 139 |
| usb | 1440×1152 | 10 | (50,40,12) | (240,-67,64) | 152 |
| open | 1440×1152 | 10 | (49,40,6) | (104,-192,232) | 180 |
| exploded | 1550×2232 | 12 | (49,40,125) | (140,-260,143) | 354 |

Exploded Z offsets by group: `[0,58,117,129,192,230]`. Open view skips groups >1 and names starting `bolt`. Everything else same scene.

## Screen harness

`firmware/main/ui.c` + `font6x8.c` compiled with `src/screen.c`:

```sh
# Run from hardware/RevB/enclosure. Set F to the DeskRelay firmware/main directory.
F=/path/to/DeskRelay/firmware/main
gcc -I "$F" src/screen.c "$F/ui.c" "$F/font6x8.c" -o screen
./screen > lcd.ppm   # P6 320x240
```

Convert PPM to PNG with Pillow; `src/lcd.png` is 2200 bytes. Sample state rows: Codex waiting (pending 1), Claude Code running, Hermes running, Docs done, Tests done; `linked=true`, unlocked, view mode. This is an offline example frame, not a live session. In `render.py`, panel is a 2×2 plane scaled to 20.4×15.3 so it spans 40.8×30.6 mm.

## Rebuild/check commands

From `hardware/RevB/enclosure/` in a checkout with a scratch copy of vendor display STEP named `lcd.step`:

```sh
cadpy src/build.py <scratch>/mesh ../outputs/pcb/DeskRelay-RevB-3D.step lcd.step
raypy src/render.py <scratch>/mesh hero 1920 15
```

`cadpy`/`raypy` are separate venv interpreters; run with `-I`. `render.py` expects `mesh/scene.json` and `<name>.stl`, writes `renders/<shot>.png`. `studio.py` in the scratch dir launched two render subprocesses and chose the five sample counts. Validate each image with Pillow and visually inspect; after exploded spacing changed, projected corners showed top/bottom were initially cropped until ortho_scale changed from 249→354.
