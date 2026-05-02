# rodin-via-blender — Claude Code skill

Convert 4-side 2D reference images (front/back/left/right) into a fabrication-ready 3D character mesh using **Hyper3D Rodin** via the **Blender MCP**, for fibreglass / FRP installation at 1.1 m (mall default) or 1.5 m / 1.8 m / 2.0 m.

Generic across any character design — handles accessories, surface relief decals, color spec sheet generation for FRP painters, the Hyper3D MAIN_SITE free-trial limitation, the FAL_AI MCP-bug bypass (direct curl to fal.ai), and the Quadriflow + Subdivision Surface "glass-smooth" finishing track.

## What it does

- Takes 4 reference images of a character → produces a watertight, scaled, fabrication-grade 3D mesh ready for FRP / fibreglass mall installation
- Auto-handles the Hyper3D / fal.ai / Blender MCP plumbing
- Outputs OBJ + STL + GLB + metadata + fabrication notes + paint colour spec for the FRP shop

## Installation

```bash
# In your home directory
mkdir -p ~/.claude/skills
cd ~/.claude/skills
git clone https://github.com/KaelNebula/rodin-via-blender.git
```

That's it. Restart Claude Code and the skill is available as `/rodin-via-blender`.

### Prerequisites

1. **Blender 3.0+** with the [BlenderMCP addon](https://github.com/ahujasid/blender-mcp) installed and configured
2. **Hyper3D Rodin** account — paid key recommended (free trial blocks image-to-3D)
3. **fal.ai account** with a valid API key — required if you use FAL_AI mode
4. **Claude Code** with Blender MCP server set up (see ahujasid's repo for setup)

## Files

```
rodin-via-blender/
├── SKILL.md                                  ← Main playbook
└── references/
    ├── 01-image-prep-and-auth.md             ← Hyper3D / fal.ai gotchas, hosting strategies
    ├── 02-generation-recipes.md              ← Rodin v2 prompts + bbox + tier per character archetype
    ├── 03-blender-orientation-units.md       ← Scene units, axis conventions, OBJ re-import quirks
    ├── 04-smoothness-tuning.md               ← Voxel / Quadriflow / Subsurf playbook
    ├── 05-decal-workflow.md                  ← Adding relief decals via Shrinkwrap + Boolean
    ├── 06-mold-feasibility.md                ← Undercuts, shell thickness, armature by scale
    ├── 07-vendor-handoff.md                  ← FRP shop package: geometry + colour spec + paint refs
    ├── 08-troubleshooting.md                 ← Catalog of failure modes + verified workarounds
    └── case-studies/
        └── apollo-mall-v1.md                 ← Worked example
```

## How to invoke

In Claude Code, drop your 4 reference images in a folder, then say:

```
/rodin-via-blender — make a 3D model from these 4 images for a 1.1m mall installation
```

Claude will walk through inputs, run the pipeline, and produce a fabrication-ready package.

## Contributing

When you encounter new failure modes or run new character archetypes, append your learnings to:
- `references/08-troubleshooting.md` (new failure modes)
- `references/02-generation-recipes.md` (new character archetypes)
- `references/case-studies/{character-name}.md` (worked examples)

Open a PR with the additions.

## Credits

Built on top of [ahujasid/blender-mcp](https://github.com/ahujasid/blender-mcp) and [DeemosTech/blender-mcp-rodin-integration](https://github.com/DeemosTech/blender-mcp-rodin-integration).

## License

MIT
