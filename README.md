# Minecraft Modding Preset

A cross-agent Minecraft modding preset that works with **DeepSeek Harness (DSH)**,
**Command Code**, and **OpenCode** using a single, shared directory structure based on
the [Agent Skills open standard](https://agentskills.io).

It turns a coding agent into a Minecraft modding engineer: vanilla-style texture
knowledge base, pure-Python texture/model generator scripts, 3D block-model design
rules, and cross-mod (NeoForge 1.21.1) compatibility tooling — all injected per session.

## Contents

```
minecraft-modding/
├── agent.cordis.yml              # DSH preset manifest (persona, skills, scripts, tools)
├── preset.yml                     # DSH preset discovery metadata
├── .agents/skills/                # SHARED skills directory (Agent Skills standard)
│   ├── minecraft-texture-design/
│   │   ├── SKILL.md               # vanilla style guide: color ramps, shading, material language
│   │   └── scripts/               # symlink → ../../scripts/
│   ├── minecraft-texture-generation/
│   │   ├── SKILL.md               # CLI docs for the generator scripts
│   │   └── scripts/               # symlink → ../../scripts/
│   ├── minecraft-model-design/
│   │   ├── SKILL.md               # 3D block models: JSON elements, UVs, z-fighting, machines
│   │   └── scripts/               # symlink → ../../scripts/
│   └── minecraft-mod-compat/
│       ├── SKILL.md               # capabilities, jar RE, recipe conditions, crash triage
│       └── scripts/               # symlink → ../../scripts/
└── scripts/                       # pure-Python stdlib, no pip installs
    ├── fetch_reference.py         # one-command vanilla reference study
    ├── gen_block.py               # tiling block texture generator
    ├── gen_item.py                # item texture generator (pickaxe recipe, vanilla-verified silhouette)
    ├── gen_pbr.py                 # normal/specular/height/emissive map generator
    ├── gen_pack.py                # resource pack zip builder
    ├── preview.py                 # mosaic / 3x3 wall / palette / analyze (no-image texture review)
    ├── mcutil.py                  # shared helpers (reads every PNG variant incl. 4-bit palette)
    ├── audit_model.py             # z-fighting, element bounds, UV window audits
    └── inspect_jar.py             # jar strings / classes / javap / has-id ghost-item checks
```

## Cross-agent compatibility

The skills live in `.agents/skills/`, which is a shared standard location:

| Agent | Discovers `.agents/skills/`? | How skills are activated |
|---|---|---|
| **DeepSeek Harness (DSH)** | Yes — via `customSkillDirs` in `agent.cordis.yml` | Injected per preset session |
| **Command Code** | Yes — native (shared location) | `/skill-name` slash command or auto-suggestion |
| **OpenCode** | Yes — native (shared location) | `skill` tool |

One directory, three agents — no duplication. The `scripts/` directory at the
repo root is symlinked from each skill directory so scripts resolve correctly
regardless of which agent loads the skill.

## What the agent gets

- **Persona** — a Minecraft modding engineer persona with the standard workflows baked in: brief → fetch vanilla reference → palette → base → tile-check → detail → PBR → LOOK → critique → fix → deliver.
- **Four skills** — the vanilla texture style knowledge base (Jappa/Compliance checklist), the generator CLI docs, 3D model design (depth layering, per-face UV conventions, `audit_model.py` after every model change), and cross-mod integration rules (capabilities on every face, `inspect_jar.py has-id` before writing recipes, `neoforge:conditions` fallbacks).
- **Runnable toolset** — pure-Python texture generators and modding detector scripts that run with no external dependencies.

## Installation

### For DSH

Place the `minecraft-modding/` directory into your DSH agent-presets location
(e.g. `~/.dsh/.agent-presets/`), or clone this repo there directly:

```bash
ln -s /path/to/minecraft-modding-preset ~/.dsh/.agent-presets/minecraft-modding
```

Then start a DSH session with the `minecraft-modding` preset.

### For Command Code

Clone or place the preset in any project, then install the skills:

```bash
cmd skills add AxoIsAxo/minecraft-modding-preset
```

Or place the `.agents/skills/` directory directly in your project root.

### For OpenCode

Place the `.agents/skills/` directory in your project root, or install globally:

```bash
mkdir -p ~/.config/opencode/skills
cp -r .agents/skills/* ~/.config/opencode/skills/
```

## Usage

1. Install the preset (see above).
2. Start a session with the agent of your choice (DSH, Command Code, or OpenCode).
3. Ask for any Minecraft modding task — textures, block models, or mod compatibility — and the agent loads the matching skill and runs the bundled scripts.
