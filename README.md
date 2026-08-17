# Minecraft Modding Preset

A DSH agent preset that turns a coding agent into a Minecraft modding engineer: vanilla-style texture knowledge base, pure-Python texture/model generator scripts, 3D block-model design rules, and cross-mod (NeoForge 1.21.1) compatibility tooling — all injected per session.

## Contents

```
minecraft-modding/
├── agent.cordis.yml        # the preset manifest: persona, skills, scripts, tool wiring
├── preset.yml              # short name + description used for preset discovery
├── skills/
│   ├── minecraft-texture-design/SKILL.md      # vanilla style guide: color ramps, shading, material language
│   ├── minecraft-texture-generation/SKILL.md  # CLI docs for the generator scripts
│   ├── minecraft-model-design/SKILL.md        # 3D block models: JSON elements, UVs, z-fighting, machines
│   └── minecraft-mod-compat/SKILL.md          # capabilities, jar RE, recipe conditions, crash triage
└── scripts/                # pure-Python stdlib, no pip installs
    ├── fetch_reference.py  # one-command vanilla reference study
    ├── gen_block.py        # tiling block texture generator
    ├── gen_item.py         # item texture generator (pickaxe recipe, vanilla-verified silhouette)
    ├── gen_pbr.py          # normal/specular/height/emissive map generator
    ├── gen_pack.py         # resource pack zip builder
    ├── preview.py          # mosaic / 3x3 wall / palette / analyze (no-image texture review)
    ├── mcutil.py           # shared helpers (reads every PNG variant incl. 4-bit palette)
    ├── audit_model.py      # z-fighting, element bounds, UV window audits
    └── inspect_jar.py      # jar strings / classes / javap / has-id ghost-item checks
```

## What the agent gets

- **Persona** — a Minecraft modding engineer persona with the standard workflows baked in: brief → fetch vanilla reference → palette → base → tile-check → detail → PBR → LOOK → critique → fix → deliver.
- **Four skills** — the vanilla texture style knowledge base (Jappa/Compliance checklist), the generator CLI docs, 3D model design (depth layering, per-face UV conventions, `audit_model.py` after every model change), and cross-mod integration rules (capabilities on every face, `inspect_jar.py has-id` before writing recipes, `neoforge:conditions` fallbacks).
- **Runnable toolset** — pure-Python texture generators and modding detector scripts that run with no external dependencies.

## Installation

Place the `minecraft-modding/` directory into your DSH agent-presets location (e.g. `~/.dsh/.agent-presets/`), or clone this repo there directly.

## Usage

1. Install the preset (see above).
2. Start a DSH session with the `minecraft-modding` preset.
3. Ask for any Minecraft modding task — textures, block models, or mod compatibility — and the agent loads the matching skill and runs the bundled scripts.

## Requirements

- Pure-Python 3 stdlib only — no `pip installs`, no ImageMagick.
- For mod-compat work: NeoForge 1.21.1 toolchain and a jar to inspect.

## License

MIT
