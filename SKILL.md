---
name: rodin-via-blender
description: Convert 4-side 2D reference images (front/back/left/right) into a fabrication-ready 3D character mesh using Hyper3D Rodin via the Blender MCP, for fibreglass/FRP installation at 1.1 m (mall default) or 1.5 m / 1.8 m / 2.0 m. Trigger when user says /rodin-via-blender, "make a 3D character from these images", "build the mall character", "image-to-3D for fabrication", "Rodin 4-view to fibre", or provides 4 reference images and wants a smooth, watertight, scaled mesh ready for a fibreglass mold. Handles characters with accessories, surface relief decals (logos / patches / numbers), color spec sheet generation for FRP painters, the Hyper3D MAIN_SITE free-trial limitation, the FAL_AI MCP-bug bypass (direct curl to fal.ai), and the Quadriflow + Subdivision Surface "glass-smooth" finishing track. Generic across any character design — not Apollo-specific.
---

# Hyper3D Rodin → Fibre Character (Generic Pipeline)

**Pipeline at a glance:**
```
4 reference images
  → image preprocessing (clean PNG, public-host upload)
  → Rodin v2 generation (via fal.ai or Blender MCP)
  → Blender import → orient & scale to target height
  → topology classification (clean/mixed/lumpy)
  → smoothness pipeline (voxel | quadriflow | subsurf chain)
  → watertight + min-feature-thickness check
  → optional decal addition (Shrinkwrap workflow)
  → export OBJ + STL + GLB + metadata + fabrication notes
  → vendor handoff package (geometry + color spec + paint references)
```

The end deliverable is a **fabrication-ready master** for a fibreglass / FRP mall installation:
- **Watertight** (manifold, 0 non-manifold edges, 0 open edges)
- **Smooth** (FRP shop expects a model they don't have to hand-sand for hours)
- **Scaled** in real metric units to the target height (1.1 m / 1.5 m / 1.8 m / 2.0 m)
- **Mold-aware** (single piece if undercuts < 8%, split mold flagged if higher)
- **Color-specified** (Pantone-equivalent paint sheet bundled with geometry)
- **Tracked** (per-job folder + global `history.json`)

## Authoritative reference files

This main file is the playbook. Detailed recipes live in `references/`:

| File | When to consult |
|---|---|
| [`01-image-prep-and-auth.md`](references/01-image-prep-and-auth.md) | Image format errors, FAL/Hyper3D auth probe, hosting strategies (catbox vs GitHub raw) |
| [`02-generation-recipes.md`](references/02-generation-recipes.md) | Rodin v2 prompt patterns, bbox_condition presets, quality/tier matrix, character archetype recipes |
| [`03-blender-orientation-units.md`](references/03-blender-orientation-units.md) | Setting up scene units, axis conventions, OBJ re-import quirks, scale-application discipline |
| [`04-smoothness-tuning.md`](references/04-smoothness-tuning.md) | Voxel/Quadriflow/Subsurf playbook, smoothness ↔ detail tradeoff, the v1/v2/v3 progression |
| [`05-decal-workflow.md`](references/05-decal-workflow.md) | Adding relief decals (logos, patches, numbers, plasters) to existing meshes via Shrinkwrap + Boolean |
| [`06-mold-feasibility.md`](references/06-mold-feasibility.md) | Undercut analysis, single vs split mold, min-feature-thickness, armature spec by scale |
| [`07-vendor-handoff.md`](references/07-vendor-handoff.md) | What FRP shops actually need: file formats, color spec sheets, painter's reference package |
| [`08-troubleshooting.md`](references/08-troubleshooting.md) | Catalog of failure modes encountered + verified workarounds |
| [`case-studies/apollo-mall-v1.md`](references/case-studies/apollo-mall-v1.md) | Worked example — chibi mascot, 1.1 m, full session log |

---

## Inputs to collect from user (ask in one message)

1. **4 image paths** — absolute paths or URLs. Need front, back, left, right. Same character, consistent pose, plain background.
2. **Character name** — for Blender object + filenames (e.g. `MallMascot_v1`, `Apollo_mall_v1`).
3. **Body proportion** `[L, W, H]` — passed to Rodin as `bbox_condition` (must be **integers**). Defaults:
   - `[2, 2, 3]` — chibi mascot (round, slightly taller than wide). **Best for round-headed characters.**
   - `[1, 1, 2]` — standard humanoid (taller than wide).
   - `[2, 1, 2]` — chunky mascot. ⚠️ Risk: produces slab artifact when prompt mentions "holds".
   - `[1, 1, 3]` — tall slim character (lifesize human at 1.5–1.8 m).
4. **Final height in metres** — defaults: `1.1` mall standard, `1.5` lifesize child, `1.8` adult, `2.0` hero piece.
5. **Output folder** — default `~/Desktop/3D_Output/`. Per-job subfolder created: `{YYYYMMDD_HHmmss}_{character_name}/`.
6. **Fabrication intent** — single piece, pre-split mold, or single piece with separate accessories?
7. **Surface goal** — "fabrication-grade smooth" (default) or "preserve every AI-gen detail" (skip the heavy smoothing).
8. **Color spec** — does the user have Pantone codes? Or should we sample from reference images?

If any image is missing, low-resolution (<1024 px short side), or has a busy background, warn and ask before generating.

---

## Workflow (generic — adapt parameters per character)

### Step 1 — Pre-flight
```
mcp__blender__get_hyper3d_status   # confirm enabled, note MAIN_SITE vs FAL_AI mode + key type
mcp__blender__get_scene_info       # confirm Blender reachable
```

**Branch by mode + key type** (see `references/08-troubleshooting.md` for full matrix):

| Mode | Key type | Image-to-3D works? | Path |
|---|---|---|---|
| MAIN_SITE | private (paid) | ✅ | Use MCP `generate_hyper3d_model_via_images` directly |
| MAIN_SITE | free_trial | ❌ Sharp library rejects all images | Tell user to switch to FAL_AI mode with private key, OR use text-to-3D |
| FAL_AI | private | ✅ via curl bypass (MCP plugin broken) | See `references/01-image-prep-and-auth.md` for the curl pipeline |
| FAL_AI | invalid key | ❌ HTTP 401 | Auth probe first; ask user to fix in Blender preferences |

### Step 2 — Validate + preprocess images
```python
from PIL import Image
for path in [front, back, left, right]:
    im = Image.open(path)
    print(f"{path}: {im.size}  mode={im.mode}")
    # Re-encode to clean RGB PNG in colon-free /tmp path (Sharp rejects some JPGs)
    im.convert('RGB').save(f"/tmp/clean_{name}/{view}.png", 'PNG', optimize=True)
```
Full preprocessing recipe in `references/01-image-prep-and-auth.md`.

### Step 3 — Generate
- **MAIN_SITE paid**: `mcp__blender__generate_hyper3d_model_via_images(input_image_paths=..., bbox_condition=...)`
- **FAL_AI private**: upload images to public host (catbox.moe or your GitHub raw URL), POST to `https://queue.fal.run/fal-ai/hyper3d/rodin` directly via curl

**Prompt pattern** (avoid the slab artifact):
> "Single solid [character_type] character, [silhouette], [accessory] integrated as part of the form, smooth uniform surfaces, **no held items, no horizontal protrusions**, plain colour blocks, single watertight form for fibreglass mall installation"

Never use the words **"holds", "holding", "carrying"** — Rodin produces a flat horizontal slab fused to the body.

Recipes per character archetype (chibi / humanoid / tall slim / chunky) in `references/02-generation-recipes.md`.

### Step 4 — Poll until done

Exponential backoff: 5 s → 7.5 s → 11 s → 17 s → 25 s → 30 s. At ≥95 % progress, switch to fixed 15 s.

### Step 5 — Import + orient + scale to target height
- Import GLB (preserves Rodin's PBR textures for color preview)
- Apply transforms: `transform_apply(location=True, rotation=True, scale=True)`
- Center origin: `origin_set(type='ORIGIN_GEOMETRY', center='BOUNDS')`
- Re-floor on Z=0
- Scale uniformly so Z dim equals target height

⚠️ **OBJ re-import gotcha**: re-imported OBJs often come back with axis convention swapped (Y becomes height instead of Z). See `references/03-blender-orientation-units.md`.

### Step 6 — Topology classify, then smooth

```python
quad_ratio = quads / total_polys
area_cv = stdev(face_areas) / mean(face_areas)
# CLEAN  : quad_ratio > 0.7  AND  area_cv < 1.5  → light pipeline
# MIXED  : quad_ratio > 0.4  OR   area_cv < 2.5  → moderate pipeline
# LUMPY  : otherwise                             → full FRP-grade pipeline
```

Then pick the surface-smoothness target:

| Goal | Pipeline |
|---|---|
| **Preserve AI detail (e.g. designed lattice)** | Voxel @ 2 mm + Corrective Smooth × 5 + Laplacian × 2 |
| **Fabrication-grade smooth (recommended)** | Voxel @ 1.5 mm + Smooth × 25 + Decimate + Smooth × 30 + Laplacian × 5 + Subsurf × 1 |
| **Hero piece, max smooth** | Voxel @ 1 mm + heavy smooth chain + Subsurf × 2 (millions of polys, slow) |

Full playbook with knob explanations in `references/04-smoothness-tuning.md`.

### Step 7 — Watertight + feature-thickness check

```python
bpy.ops.mesh.print3d_check_all()   # if 3D-Print Toolbox enabled
# Manual fallback: bmesh non-manifold + open-edge count
```

Min feature thickness via BVH ray-cast: flag verts with local thickness < 5 mm at final scale (FRP mould-safety threshold).

### Step 8 — Optional: add relief decals (logos, patches, numbers)

For a designed surface decal (e.g. a band-aid, a logo, a numeric character) that the AI dropped or rendered poorly:

1. Build the decal as a parametric mesh (Plane / Bezier curve) in Blender
2. Bevel corners → Solidify → Edge bevel → Subsurf
3. Position floating ~5 mm outside the target body surface
4. Shrinkwrap with `wrap_method='NEAREST_SURFACEPOINT'` and offset 0.0015 m
5. Boolean Union onto body, OR keep as separate object for swappable mold

Full recipe + iteration loop with screenshots in `references/05-decal-workflow.md`.

⚠️ **Hand-paint alternative**: for thin/painted-on details (text, fine logos, single curves like "6" or "★"), **don't model them** — bundle a paint reference image with the geometry and let the FRP shop hand-paint at finishing stage. Hand-painted decals are crisper than 3D-modelled relief at this scale. See `references/07-vendor-handoff.md`.

### Step 9 — Mold feasibility report

```python
down_pct = 100 * len([p for p in mesh.polygons if p.normal.z < -0.3]) / total_polys
# > 8% → split mold recommended (along horizontal seam at head/body junction)
```

Shell thickness + armature by height tier in `references/06-mold-feasibility.md`.

### Step 10 — Export + metadata + history

```
{job_dir}/
├── {name}.obj          # primary for FRP shop CNC carve
├── {name}.stl          # backup / 3D-print master
├── {name}.glb          # client preview (smooth pipeline drops textures; for textured preview use raw.glb)
├── raw.glb             # original AI output (audit trail; has textures)
├── metadata.json       # full pipeline log + FRP specs
├── fabrication_notes.txt  # one-page brief for the FRP shop
├── color_spec.md       # paint reference sheet (Pantone/RGB/hex, region map)
└── preview_*.png       # multi-angle renders (textured + clay shading)
```

Append entry to `~/Desktop/3D_Output/history.json` (rolling index).

### Step 11 — Vendor handoff package

For FRP shops the geometry file is **only one of three things they need**. They hand-paint everything — they do NOT read textures from your 3D file. Bundle:

1. Geometry: `OBJ + STL` (confirm format with the shop)
2. Color reference: original 4 photos + textured renders + cropped close-ups for tricky areas
3. Paint spec sheet: `color_spec.md` with Pantone-equivalent codes per region + hex values

Full vendor brief template in `references/07-vendor-handoff.md`.

---

## Defaults summary

| Param | Default | When to override |
|---|---|---|
| `bbox_condition` | `[2, 2, 3]` chibi or `[1, 1, 2]` humanoid | Per character archetype — see `02-generation-recipes.md` |
| Quality / tier | `medium` / `Regular` for preview, `high` / `Detail` for fabrication-bound | Step up to `extra` / `Smooth` for ≥ 1.5 m hero pieces |
| `geometry_file_format` | `glb` (preserves Rodin v2 quad topology + textures) | Convert to OBJ/STL inside Blender, never at the API |
| Final height | 1.1 m (mall) | Confirm with user — 1.5 / 1.8 / 2.0 m for taller builds |
| Smoothness pipeline | "Fabrication-grade smooth" (Voxel 1.5 mm + Smooth + Subsurf 1) | "Preserve AI detail" if user wants every AI feature kept |
| Voxel size | 1.5 mm (smooth) or 2 mm (detail-preserving) | Tune per case — smaller = more detail, more polys |
| Smooth iterations | 25 + 30 (smooth pipeline) or 5 (detail pipeline) | More = softer, less = crisper features |
| Subsurf level | 1 (Catmull-Clark) | Level 2 only for hero pieces; explodes poly count |
| Decimate target | 300 k polys | Bigger pieces (≥ 1.5 m) can take 500 k for surface fidelity |
| Shell thickness (FRP) | 4 / 5 / 6 / 7 mm by height tier (see `06-mold-feasibility.md`) | Confirm with shop |
| Armature | None / Ø20 / Ø25+plate / welded cage by height tier | Mandatory at ≥ 1.6 m |
| Output formats | OBJ + STL + GLB + raw.glb + metadata.json + color_spec.md + fabrication_notes.txt + previews | Full handoff package |

---

## Confirmation flow before any paid generation

```
🎨 Rodin generation preview

Character:    <name>
Images:       front=..., back=..., left=..., right=...
Proportion:   bbox_condition = [L, W, H]
Final size:   1.1 m tall (or whichever target)
Output:       ~/Desktop/3D_Output/{ts}_<name>/
Mode:         MAIN_SITE paid / FAL_AI private / etc.
Smoothness:   "Fabrication-grade smooth" / "Preserve AI detail"
Estimated:    ~$0.40 / gen on FAL_AI; budget 3-6 generations to dial in

You'll get: OBJ + STL + GLB + metadata.json + fabrication_notes.txt
            + color_spec.md + multi-angle preview renders
            + vendor-ready handoff package

Confirm generate? (y / yes / 確認)
```

On confirm: proceed Step 1 → 11. On anything else: stop and ask what to change.

---

## Confirm-before-credit-spend rules (per Jack's preferences)

- Always show preview + wait for explicit `y` / `yes` / `確認` before:
  - Any Rodin generation API call
  - Any operation that takes >30 s
  - Any operation that destructively modifies the mesh (Boolean Union, voxel remesh)
- **Incremental cuts on AI mesh**: when trimming artifacts (e.g. extruded slab from "holds" prompt), do small cuts in multiple passes with screenshot + manifold check between each. Never one big aggressive Boolean cut. (Apollo_v2 lesson: a single big Boolean DIFFERENCE can carve a tunnel through the body if the cut bbox is wider than expected.)

## Safety: save Blender before destructive ops

Per ahujasid's BlenderMCP README — `execute_blender_code` runs arbitrary Python in Blender, which can crash the running session and lose all unsaved work. The Apollo session lost a partially-built plaster decal when Shrinkwrap-PROJECT crashed Blender mid-apply. **Tell the user to `Ctrl+S` (save .blend file) before any of these:**

- Voxel remesh on a 1M+ poly mesh
- Quadriflow on dense meshes
- Boolean Union with EXACT solver
- Shrinkwrap PROJECT mode on dense targets
- Subdivision Surface level 2 on > 200k polys
- Anything you've never run on this character before

Volatile work (sculpt strokes, parametric build before applying modifiers) is the most likely to be lost. If a crash does happen, fall back to the last saved .blend OR re-import from the per-job folder's `raw.glb` / `Apollo_mall_v2.obj` etc.

---

## Continuous-improvement loop

This skill is built to learn from every new character. After each fabrication run:

1. If a new failure mode is encountered, add it to `references/08-troubleshooting.md` with the exact error + verified fix
2. If a new character archetype is run (different bbox shape, accessory style, body proportions), add the working prompt + bbox + smoothing settings to `references/02-generation-recipes.md`
3. If a new smoothness target is hit, add the knob settings to `references/04-smoothness-tuning.md`
4. Add the worked job as a case study under `references/case-studies/{char_name}.md` so future runs can compare

This is what makes the skill stronger over time — not generic Blender knowledge, but **production gotchas and verified recipes** that don't appear in any cookbook.

---

## External references (verified 2026-05)

The full citation list lives at the end of `references/04-smoothness-tuning.md`. Key sources:

- **Hyper3D / Rodin docs**: hyper3d.ai, hyperhuman.deemos.com/api/v2/rodin, fal.ai/models/fal-ai/hyper3d/rodin
- **Blender 5.1 manual**: docs.blender.org/manual/en/latest/ (units, modifiers, 3D Print Toolbox)
- **Blender MCP**: github.com/ahujasid/blender-mcp + github.com/DeemosTech/blender-mcp-rodin-integration
- **Real-world units**: Vagon "How to Use Blender for 3D Printing" + Daler 3D Print Manual
- **FRP fabrication**: caamatech "From Concept to Creation" (full pipeline), artvisionsculptures.com (1:1 scale), Sculpteo Blender 3D-print tutorial
- **Rodin v2 quad topology**: WaveSpeed.ai blog "Introducing Hyper3D Rodin v2" + Scenario knowledge base "Rodin Hyper3D Models — The Essentials"
- **NotebookLM source**: "Blender-Rodin to Fabrication: A Guide for Large-Scale Sculptures" (Jack's notebook 424b9fbe) — 38 cookbook sources covering Blender tutorials, Rodin v2 settings, FRP workflow, units/scale, MCP integration

---

## Quick lookup — when you hit a problem

| Symptom | First place to look |
|---|---|
| "Input buffer contains unsupported image format" | `01-image-prep-and-auth.md` § Image format errors |
| Hyper3D MAIN_SITE returns Sharp error on every image | `01-image-prep-and-auth.md` § Free trial limitation |
| fal.ai HTTP 401 / 422 | `01-image-prep-and-auth.md` § Auth probe |
| Slab artifact (flat extrusion fused to body) | `02-generation-recipes.md` § "Holds" prompt failure |
| Re-imported OBJ is rotated / lying on its side | `03-blender-orientation-units.md` § OBJ axis quirks |
| Visible voxel grid noise on smooth surfaces | `04-smoothness-tuning.md` § Eliminating voxel grid |
| Quadriflow silently does nothing | `04-smoothness-tuning.md` § Quadriflow prerequisites |
| Decal won't follow curved surface | `05-decal-workflow.md` § Shrinkwrap method choice |
| FRP shop asks "what colour?" | `07-vendor-handoff.md` § Color spec sheet |
| Mesh has 8 % + downward faces | `06-mold-feasibility.md` § Split mold strategy |
| Anything else weird | `08-troubleshooting.md` |
