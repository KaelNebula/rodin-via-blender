# Rodin v2 Generation Recipes

Verified prompt + parameter recipes for each character archetype encountered. Add new archetypes as you run them.

---

## Universal rules

1. **`bbox_condition` must be integers**: `[2, 2, 3]` not `[1, 1, 1.5]`. Floats return HTTP 422.
2. **Never use the words "holds", "holding", "carrying"** in prompts. Rodin produces a **flat horizontal slab fused to the body** under that wording. Describe held items as part of the silhouette instead.
3. **Use `condition_mode: "concat"`** for multi-image input — Rodin processes the four views as separate constraints rather than averaging them.
4. **Always request `geometry_file_format: "glb"`** — preserves Rodin v2's clean quad topology + textures. Convert to OBJ/STL inside Blender, not at the API.
5. **Quality / tier matrix:**

| Use case | `quality` | `tier` | Polycount | Notes |
|---|---|---|---|---|
| Quick concept preview | `low` | `Sketch` | ~18 k quads | Cheapest; iterate prompts here |
| Client review render | `medium` | `Regular` | ~18 k quads | Default for first generations |
| **Fabrication-bound** (≥ 1.1 m FRP) | `high` | `Detail` | ~50 k quads | Use when committing to mold |
| Hero / signature piece (≥ 1.5 m) | `extra` | `Smooth` | ~50 k quads + cleaner | Premium; for indoor display 6+ months |

For a 1.5 m+ piece that lives indoors for 6+ months, generate at `high` / `Detail` minimum — the surface area at scale magnifies any AI-gen lumpiness, and re-running the FRP layup is far more expensive than the extra API credit.

---

## Recipe — Chibi mascot (round head, small body, integrated accessory on head)

### Reference signature
- Big round head, smaller round body underneath
- Tiny arms, small round feet
- Head accessory (hat, bun, flower) sitting on top — designed to read as part of the silhouette
- Optional held item against the body

### Settings (verified on Apollo, 2026-05)

```json
{
  "input_image_urls": [...],
  "condition_mode": "concat",
  "bbox_condition": [2, 2, 3],
  "prompt": "Single solid chibi mascot character with rounded head and small body, integrated decoration on head, tiny arms tucked at sides flush with body, two small round feet at base, no held items, no horizontal protrusions, smooth uniform chibi surfaces, plain colour blocks, single watertight form for fibreglass mall installation",
  "geometry_file_format": "glb",
  "material": "PBR",
  "quality": "medium",
  "tier": "Regular"
}
```

### What survives
- Head + body silhouette ✅
- Head accessory ✅ (treated as integrated to silhouette)
- Held front item ⚠️ (rendered, but smoothed and blocky)
- Eyes/mouth/cheek dashes ✅ (preserved as relief)
- Designed lattice / scoring patterns ✅ if they're ≥5 mm wide (tested on Apollo's bun-shell)

### What gets dropped (need post-fix)
- Small surface decals (logos, "6"-curls, plasters) — Rodin omits or smooths these. Strategies: hand-paint at finish, OR add as relief geometry in Blender (see `05-decal-workflow.md`)
- Fine text or numerals on body
- Asymmetric small details

---

## Recipe — Standard humanoid (head, torso, limbs)

### Reference signature
- Adult/teen body proportions
- T-pose or A-pose strongly recommended (separates limbs from body)
- Optional clothing details

### Settings

```json
{
  "bbox_condition": [1, 1, 2],
  "prompt": "Single solid stylized humanoid character in T-pose, smooth uniform surfaces, plain colour blocks, no separate held items, single watertight form for fibreglass mall installation",
  "tier": "Detail"
}
```

⚠️ Always use T-pose or A-pose reference images for humanoids. Rodin fuses limbs to body otherwise.

---

## Recipe — Tall slim character (e.g. lifesize 1.5–1.8 m human figure)

### Settings

```json
{
  "bbox_condition": [1, 1, 3],
  "prompt": "Single solid lifesize human character in A-pose, realistic proportions, smooth uniform surfaces, no held items, no horizontal protrusions, single watertight form for fibreglass mall installation",
  "tier": "Smooth"
}
```

For pieces ≥ 1.5 m, step up `quality` to `extra` and `tier` to `Smooth` — the surface area at scale magnifies AI lumpiness.

---

## Recipe — Chunky mascot (wide proportions, broad body)

### Settings

```json
{
  "bbox_condition": [2, 1, 2],
  "prompt": "Single solid chunky stylized mascot character, broad rounded body, short stubby limbs, smooth uniform surfaces, no held items, single watertight form for fibreglass mall installation",
  "tier": "Detail"
}
```

⚠️ Higher slab-artifact risk on this bbox. Triple-check there are no "holds"-style words anywhere in the prompt.

---

## Strategies for accessories

Accessories are anything separable from the base body silhouette. Decide strategy **before** generating, because each requires a different approach.

### Strategy A — Single-pass embedded (default)

Generate WITH accessories visible in all 4 views. Rodin fuses them into one mesh.

**Use when**: hats, glasses, badges, small handheld items, capes, costume details, anything < 20 % of body volume.

**Prompt pattern**: "with [accessory] integrated as part of the silhouette".

**Pitfall**: Rodin treats large held items (signs, swords, banners, big buns) as flat slabs. If the accessory is bigger than a hand can plausibly hold, switch to Strategy B.

### Strategy B — Multi-pass separate

Generate the base character without accessories, then generate each accessory as its own job, then assemble in Blender.

**Use when**: signs/boards, weapons, large product replicas (e.g. mascot holding a giant boba cup), branded items that may need to be swapped, sharp branding text.

**Workflow**:
1. Edit reference images in Photopea — paint over accessories with base-skin colour
2. Generate base character with cleaned 4-view set
3. For each accessory, gather/generate its own 4-view set (or single image + text prompt for simple props)
4. Run a second Rodin generation per accessory
5. In Blender: import all → snap accessory to character → parent or Boolean Union

**Why this matters for FRP**: separable accessories let the shop mold them individually (cleaner mold, easier paint, swappable for refresh campaigns).

### Strategy C — Hybrid (accessory generated, body painted)

Generate clean character body. **Don't model branded text/logos in 3D at all** — flatten the area on the chest/sign and let the FRP shop paint it on.

**Use when**: logos, fine numerals, single thin curves, anything that would be sharper as paint than as relief.

The hand-painted result is crisper than 3D-extruded text every time at this scale.

---

## Multi-image quality requirements

Rodin v2 multi-image is sensitive to input. A bad set of 4 images cannot be rescued by post-processing.

| Requirement | Target | Why |
|---|---|---|
| Resolution | ≥ 1024 px short side; 2048 px ideal | Rodin samples textures at this resolution |
| Background | Plain white (#FFFFFF) or fully transparent PNG | Busy backgrounds bleed into geometry |
| Pose | **T-pose or A-pose** | Critical when accessories are present |
| View alignment | Centered subject, same height in frame across all 4 | Misalignment = warped silhouette |
| Lighting | Flat, neutral, even — same across all 4 | Strong shadows fuse into mesh as bumps |
| Camera | Orthographic-style (no fisheye / strong perspective) | Perspective distortion creates lopsided meshes |
| Consistency | Identical character details across all views | Inconsistencies = floating geometry / blobs |

If user provides photos (not illustrations), additionally suggest:
- Removing background first (rembg, Photoshop, or remove.bg)
- Resampling to consistent dimensions (e.g. all 4 at 2048×2048 with subject centered)

---

## Cost / time budget guidance

| Tier | Time per gen | Approx cost | When |
|---|---|---|---|
| Sketch / low | 30–45 s | $0.20–0.30 | Iteration only |
| Regular / medium | 60–120 s | $0.40–0.60 | Default first run |
| Detail / high | 120–180 s | $0.60–0.90 | Fabrication-bound master |
| Smooth / extra | 180–300 s | $0.90–1.50 | Hero pieces ≥ 1.5 m |

Budget **3–6 generations** per character to dial in proportions, prompts, and bbox.

---

## When the user says only "make the character" without 4 images

Don't assume. Ask for the 4 image paths. If they only have one image, two paths:
1. Use `mcp__blender__generate_hyper3d_model_via_text` with a description (lower quality, faster)
2. Use single-image mode of Rodin (still works but quality is lower for fabrication)

For mall installation FRP work, always push the user toward 4 well-shot reference images. The quality difference at 1.1 m+ scale is night-and-day.
