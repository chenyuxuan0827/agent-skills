---
name: cad-product-renders
description: "Render CAD assemblies as Blender Cycles product shots."
version: 1.0.0
author: chenyuxuan, Hermes Agent
license: MIT
platforms: [linux]
metadata:
  hermes:
    tags: [cad, rendering, blender, cycles, product-visualization, enclosure, stl]
    category: engineering
    related_skills: [solidcraft-cad]
---

# CAD product renders with CadQuery and Blender Cycles

Turn verified CAD geometry into presentation renders (hero, top, detail, open, exploded) with procedural materials, studio lighting, 3D surface legends and real device-screen content. No image-generation model and no hand painting. Use actual STEP geometry; treats renders as design illustrations, not photos or fabrication evidence.

## When to Use

- User asks for product, hero, exploded or assembly renders from a CAD/PCB/enclosure project.
- You have STEP/STL parts and want angles, labels, materials and a screen mock-up to share in a README or review.
- A device screen must faithfully show the firmware's UI instead of an invented screenshot.
- Don't use for flat vector illustration, UI mock-ups or concept art with no real geometry; use a design/drawing skill instead.

## Prerequisites

Use separate Python environments: Blender's `bpy` wheel is large and conflicts with many packages.

```sh
python3 -m venv cad
cad/bin/python -m pip install 'cadquery==2.8.0' 'trimesh==5.2.6' pillow
python3 -m venv ray
ray/bin/python -m pip install 'bpy==5.3.1' pillow
```

- Run scripts with `ray/bin/python -I script.py` so the parent session's packages do not shadow bpy or CadQuery.
- A GPU is not required; CPU Cycles renders a 1920px product shot in seconds to a minute at 10-15 samples with denoise.
- Fonts used by the reference implementation: DejaVu Sans, DejaVu Sans Bold and DejaVu Sans Mono. Set `FONTDIR` if they live outside the system font directory.
- Keep large scratch inputs (copied vendor STEP/STL, renderer meshes) outside the repository.

## Pipeline

### 1. Collect real geometry and lock a coordinate system

- Import the actual carrier/PCB STEP and vendor module STEP with `cadquery.importers.importStep`. Print solid count and bounding box; confirm axis, units (mm) and orientation before modelling around them.
- Use the same absolute millimetres for CAD and rendering. Pick e.g. board bottom `z=0`, +Z up, +X toward USB; write it down in the README.
- Confirm mechanical details from datasheets, not from generic library models: footprint origin vs shaft axis, actual purchased key height vs vendor STEP, active display area vs board centre. Treat unknown parts as simplified reference envelopes and say so.
- Keep original vendor files out of the published package; generate your own geometry from parameters.

### 2. Build enclosure and export render meshes

1. Model your own parts as parametric solids (e.g. CadQuery `Workplane`)—separate real printable parts from reference shapes such as screws, DevKit, displays or leads.
2. Validate every printable part: valid BRep, one solid, one watertight connected volume, positive volume.
3. Save two outputs per real part:
   - Production print STL: transformed into print orientation with the bottom at Z=0.
   - Render mesh: the same solid in assembly coordinates, exported to a scratch mesh directory.
4. Emit a `scene.json` manifest keyed by mesh name, each with `bb` (`[xmin,ymin,zmin,xmax,ymax,zmax]`), `color` (palette key), `group` (layer index for exploded view), `print` (real vs reference). This file is the single interface between CAD and renderer.
5. Write `checks.json` with input STEP hashes, per-part volumes/bboxes and interference results. Broad-phase bbox rejection first, then exact solid intersection; flag overlap above a documented threshold (e.g. 0.001 mm³). Re-import the STEP and assert valid and expected solid count. **Only render models that passed.**

### 3. Assemble the Cycles scene in code

Use Python `bpy`, starting from `bpy.ops.wm.read_factory_settings(use_empty=True)`:

- For each entry in `scene.json`: import the STL with `bpy.ops.wm.stl_import`, append a material, set its base colour (convert sRGB hex to linear via `pow(c/255, 2.2)`), roughness, metallic, and optional procedural bump. Shade smooth by angle (~0.57 rad, keep sharp edges) for designed hard-surface parts; leave reference meshes faceted or simple.
- Use Principled BSDF. Reference palette: ivory `EEE9DA` (r=.4, metal=.06), slate `303C45` (r=.42, metal=.11), orange `FF5A18` (r=.34, metal=.07), metal `404B51` (r=.27, metal=.76), rubber `161B1D` (r=.67), floor `AEB6B9` (r=.74). Add grain with Noise Texture scale 9 -> Bump distance .023, strength .27 on moulded parts.
- For an exploded view, move every mesh in group `g` up by a per-group millimetre offset; use offsets that keep all layers visible (e.g. `[0,58,117,129,192,230]`). These are illustrative, not assembly distances.
- For an open/interior shot, filter meshes by group and hide fasteners; add simplified internal props (knobs, board, connectors) as needed.
- Add a large floor plane at `z = lowest_foot_z - 0.01` with matte material.
- Studio lights: rectangular area lights aimed at the product, warm key + cool fill + rim + low front fill. World background light blue-grey (linear approx `.73,.81,.98`) at strength .42; this produces soft reflections and readable dark surfaces. Add extra soft lights for exploded views.
- Camera: orthographic for a product look; set `ortho_scale`, location and rotation using `to_track_quat('-Z','Y')`. Use per-shot presets for target, offset vector and scale.

### 4. Surface artwork and wordmarks

Create legends as 3D objects, not a flat overlay:

- Text: `bpy.ops.object.text_add`, load DejaVu TTF via `bpy.data.fonts.load`, set `.data.body`, `.data.size` (mm), `.data.align_x/y='CENTER'`, material colour, and place ~0.02 mm above the surface to avoid z-fighting. Brand name: bold ~4 mm; button labels: ~2.1 mm; small codes: Mono ~2.2 mm.
- Icons and ruler ticks: POLY curves with `bevel_depth = weight/2` and fill caps, coloured like printed ink.
- These are **render-only** wordmarks. If a physical marking is planned, also export a separate 1:1 SVG/print artwork; do not claim the STEP is engraved.
- Layer panel branding onto a plain area beside the screen rather than over it unless intended. Check text legibility and overlap in the actual render.

### 5. Device screen from real firmware

Do not invent a fake screenshot if firmware UI code exists:

1. Compile a small offline harness with the real UI/drawing code and font table. Provide fake display hooks (`display_fb()`, empty `display_flush()`) and sample state; emit a PPM/PGM framebuffer.
2. Convert to PNG (e.g. Pillow); verify exact dimensions (e.g. 320×240) and that regenerating matches byte-for-byte.
3. In Blender create a plane at the active display area, assign dark emissive material and an Image Texture node with `interpolation='Closest'`; connect Color -> Emission Color, emission strength ~1.5, Specular IOR Level low (~0.06); raise the plane ~0.013 mm above vendor glass to prevent coincident-face artifacts.
4. State clearly that screen contents are an offline example state, not live hardware.

### 6. Rendering defaults

| Setting | Value |
|---|---|
| Engine | Cycles (CPU) |
| Samples / adaptive | 10-15 samples, adaptive threshold .05, denoise on |
| Bounces | max 5, diffuse 2, glossy 3 |
| Resolution | width as requested; height = width × 0.8 normal, × 1.44 exploded |
| Output | PNG RGB |
| Colour management | AgX, look `AgX - Medium High Contrast` |
| World | RGB approx (.73,.81,.98), strength .42 |
| Camera | Orthographic, clip_end 3000 mm |

Reference shot presets (mm; target, camera offset, ortho_scale): hero `(49,40,14)`, `(110,-184,231)`, `178`; top `(49,40,18)`, `(0,0,260)`, `139`; usb `(50,40,12)`, `(240,-67,64)`, `152`; open `(49,40,6)`, `(104,-192,232)`, `180`; exploded `(49,40,125)`, `(140,-260,143)`, `354`. Change these per model and check framing; do not copy blindly.

Render each shot in a fresh process (same `render.py mesh hero 1920 15` style), optionally two processes in parallel on a 10-core/8 GB machine. A single process with global `bpy` state can leak materials/objects between shots.

## Pitfalls

- **Orthographic framing:** with auto sensor fit, `ortho_scale` spans the longer image dimension; for tall exploded shots the width shrinks. Project all translated bbox corners onto the camera's right/up axes and leave ≥10% margin on every side—including the top knob and bottom foot. Recheck after changing explode spacing.
- **Text:** font file missing = black/missing text or cryptic error. Use absolute `FONTDIR`; place labels 0.015-0.03 mm above faces; 3D text defaults lie in XY, so check camera orientation for side labels.
- **Coincident faces:** a screen plane exactly on the vendor mesh or labels exactly on the cover can z-fight. Offset slightly and/or use emissive material. Lift screen by ~0.013 mm rather than enlarging geometry.
- **Vendor mesh warnings:** Blender may log `Removed N degenerate triangles during import` for reference STEP-derived STL. Do not confuse this with print STL failure; validate print meshes separately with trimesh (`is_volume`, `is_watertight`, one connected component).
- **Scale:** CadQuery mm coordinate values passed directly to Blender become metres numerically; the scene still looks coherent because all values are consistent, but keep units in mm everywhere and note lighting powers are in Blender's arbitrary units—tune by result.
- **Don't hide interference with render settings:** collision checks run on exact CAD solids before meshes are exported. A good-looking picture is not proof of printability or electrical validity.
- **Thread and insert simplification:** render thread roots, flattened shafts and plug envelopes as simplified nominal shapes; document assumptions and check real fit with a coupon.
- **Validation:** after resizing or re-exploding, inspect the actual PNG. Automated border-pixel checks catch crop but not overlapping labels; use vision inspection on every final view.
- **Licensing/attribution:** keep third-party vendor models and fonts out of released packages; mark original renders/license terms and state they are illustrative.

## Verification

- `scene.json` mesh count matches checked CAD parts + documented references; input hashes match final STEP outputs.
- Each print STL is one watertight volume at print orientation; STEP re-import valid.
- All final PNGs exist, open with Pillow, have expected dimensions/aspect, and show no clipped geometry in actual inspection.
- Screen PNG regenerated from firmware source matches the texture used; label text is legible at the intended output size.
- Report honestly: renders are CAD-based illustrations, not photographs or proof of physical assembly; no fabricated physical test results.

## Working example

The [DeskRelay M01 project](https://github.com/chenyuxuan0827/DeskRelay) implements the full pipeline in [`hardware/RevB/enclosure/src/build.py`](https://github.com/chenyuxuan0827/DeskRelay/blob/main/hardware/RevB/enclosure/src/build.py) (CadQuery mesh/manifest/checks) and [`hardware/RevB/enclosure/src/render.py`](https://github.com/chenyuxuan0827/DeskRelay/blob/main/hardware/RevB/enclosure/src/render.py) (bpy Cycles scene); exact numbers, labels, camera presets and screen harness are captured in `references/deskrelay-pipeline.md`. Full rebuild commands are in [`hardware/RevB/enclosure/README.md`](https://github.com/chenyuxuan0827/DeskRelay/blob/main/hardware/RevB/enclosure/README.md).
