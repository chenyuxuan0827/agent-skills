# CAD Product Renders

An open agent skill for turning **verified CAD assemblies** into presentation-quality product renders with **CadQuery** and **Blender Cycles**.

It covers physical materials, studio lighting, orthographic product shots, exploded views, 3D surface legends and device screens driven by real firmware UI code. It does not use an image-generation model or hand-painted mock-ups.

## What it produces

- Hero, top, port-detail, open-case and exploded views from the same assembly
- Procedural PBR materials, warm/cool area lighting and soft contact shadows
- Lettering, button glyphs and ruler marks rendered as real 3D geometry
- Device screen rendered from the firmware's own framebuffer output
- A repeatable pipeline from STEP → checked meshes → `scene.json` → PNG

## Repository structure

```text
SKILL.md                         Main agent instructions and workflow
references/deskrelay-pipeline.md Worked example with exact parameters
LICENSE                          MIT
```

## Install

Clone this repository as a skill folder inside your agent's skills directory. For a Hermes Agent profile, for example:

```sh
mkdir -p ~/.hermes/skills/engineering
git clone https://github.com/chenyuxuan0827/cad-product-renders.git \
  ~/.hermes/skills/engineering/cad-product-renders
```

The skill entry point is `SKILL.md` at the repository root. No build step is needed. Load it when a task asks for product renders, exploded diagrams, CAD visualization, or a faithful device-screen mock-up.

## Requirements

The workflow uses separate Python environments:

```sh
python3 -m venv cad
cad/bin/python -m pip install 'cadquery==2.8.0' 'trimesh==5.2.6' pillow
python3 -m venv ray
ray/bin/python -m pip install 'bpy==5.3.1' pillow
```

It was originally developed and verified on Linux with Blender 5.3.1 Cycles, CadQuery 2.8.0 and trimesh 5.2.6. The DejaVu fonts are used for the example labels. Vendor STEP models, generated meshes and fonts are not redistributed here.

## Provenance

This skill distills the rendering workflow used for the [DeskRelay M01 enclosure](https://github.com/chenyuxuan0827/DeskRelay/tree/main/hardware/RevB/enclosure) — a desktop control panel for AI coding agents. The reference file records the full parameter set from that build so the process can be reproduced and adapted.

## Scope and honesty

The renders show **designed geometry**, not photographs. Exploded offsets are illustrative, some vendor internals are simplified reference envelopes, and CAD/visual checks do not prove physical tolerances or fabrication approval. The skill includes those boundaries as required reporting points.

## License

MIT — see [LICENSE](LICENSE).
