# Hermes Skills

A public collection of reusable agent skills by Yuxuan Chen. Each skill is a self-contained folder under `skills/`, following the [Hermes Agent skills tap layout](https://hermes-agent.nousresearch.com/docs/user-guide/features/skills).

The repository is both a browsable catalog and an installable skill tap.

## Available skills

| Skill | What it does |
|---|---|
| [cad-product-renders](skills/cad-product-renders/SKILL.md) | Turn verified CAD assemblies into Blender Cycles product shots: procedural materials, studio lighting, 3D labels, firmware-driven screen textures, top/hero/open/exploded views. |

More skills will be added as reusable workflows are extracted from real projects.

## Install

Add this repository as a Hermes skill tap:

```sh
hermes skills tap add chenyuxuan0827/hermes-skills
hermes skills search cad
hermes skills install chenyuxuan0827/hermes-skills/cad-product-renders
```

Install a single skill directly without adding the tap:

```sh
hermes skills install chenyuxuan0827/hermes-skills/skills/cad-product-renders
```

Manual installation: clone the repository into your skills directory and keep the `skills/<name>/SKILL.md` structure, or copy one skill folder into an existing skills tree.

## Repository layout

```text
skills/
  cad-product-renders/
    SKILL.md
    references/
      deskrelay-pipeline.md
README.md
LICENSE
```

Each future skill goes in its own directory under `skills/` with a `SKILL.md` at its root. Supporting material lives in sibling `references/`, `templates/`, `scripts/`, or `assets/` directories. Directory names become install slugs, so use lowercase hyphens.

## Contributing

- Add one skill per directory under `skills/`.
- Keep `SKILL.md` concise; put long examples and code in `references/`, `templates/`, or `scripts/`.
- Do not commit secrets, credentials, large binaries, vendor CAD models, or fonts you cannot redistribute.
- Add the skill to the table above in the same change.
- Run a local skill validation or at least confirm the frontmatter has `name` and `description`, then open a pull request.

Unless a skill states otherwise, content in this repository is MIT licensed. See [LICENSE](LICENSE).
