# Agent Skills

A public collection of reusable `SKILL.md` workflows by Yuxuan Chen, for coding agents that support the open Agent Skills format: **Claude Code, Codex CLI, Hermes Agent, OpenCode, and similar tools**.

Each skill is a self-contained folder under `skills/` with a `SKILL.md` entry point and optional references, templates, scripts, or assets. The repository is both a browsable catalog and a directory you can link into several agents at once.

## Available skills

| Skill | What it does |
|---|---|
| [cad-product-renders](skills/cad-product-renders/SKILL.md) | Turn verified CAD assemblies into Blender Cycles product shots: procedural materials, studio lighting, 3D labels, firmware-driven screen textures, top/hero/open/exploded views. |

More skills will be added as reusable workflows are extracted from real projects.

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

Each skill goes in its own directory under `skills/` with a `SKILL.md` at its root. Supporting material lives in sibling `references/`, `templates/`, `scripts/`, or `assets/` directories. Directory names use lowercase hyphens.

## Install

Clone the collection once:

```sh
git clone https://github.com/chenyuxuan0827/agent-skills.git ~/agent-skills
```

The canonical skill source is `~/agent-skills/skills/<name>/`. Link or copy one skill folder into the location your agent scans. Reload or restart the agent after installation if it does not watch the directory.

### Claude Code

Claude Code loads personal skills from `~/.claude/skills/<name>/SKILL.md` and project skills from `.claude/skills/<name>/SKILL.md`.

```sh
mkdir -p ~/.claude/skills
ln -s ~/agent-skills/skills/cad-product-renders ~/.claude/skills/cad-product-renders
```

For a project-local install, copy or link the folder into `.claude/skills/cad-product-renders/` and commit it. In Claude Code you can invoke it explicitly as `/cad-product-renders`, or let Claude load it when the task matches its description.

### Codex CLI

Codex scans `.agents/skills/<name>/SKILL.md` from the current directory up to the repository root, and `~/.agents/skills/<name>/SKILL.md` for user-wide skills.

```sh
mkdir -p ~/.agents/skills
ln -s ~/agent-skills/skills/cad-product-renders ~/.agents/skills/cad-product-renders
```

For a project-local install, copy or link the folder into `.agents/skills/cad-product-renders/` in the project.

### Hermes Agent

Hermes can use this repository as a skill tap:

```sh
hermes skills tap add chenyuxuan0827/agent-skills
hermes skills search cad
hermes skills install chenyuxuan0827/agent-skills/cad-product-renders
```

Or link the skill directly into a Hermes skills directory, for example `~/.hermes/skills/engineering/cad-product-renders`.

### Other agents

If an agent loads `SKILL.md` files from a custom directory, point it at `~/agent-skills/skills/cad-product-renders/` or copy that folder into the expected location. Avoid duplicating the skill content: a symlink keeps every agent on the same checkout and lets `git pull` update all of them.

On Windows, copy the skill folder instead of using `ln -s` unless Developer Mode or elevated privileges allow symlinks. Keep the folder name `cad-product-renders` so the `name:` in `SKILL.md` and the install slug match.

## Contributing

- Add one skill per directory under `skills/`.
- Keep `SKILL.md` concise; put long examples and code in `references/`, `templates/`, or `scripts/`.
- Write portable frontmatter: `name`, `description`, and optional license/metadata; do not depend on one vendor's private tool names.
- Do not commit secrets, credentials, large binaries, vendor CAD models, or fonts you cannot redistribute.
- Add the skill to the table above in the same change, then open a pull request.

Unless a skill states otherwise, content in this repository is MIT licensed. See [LICENSE](LICENSE).
