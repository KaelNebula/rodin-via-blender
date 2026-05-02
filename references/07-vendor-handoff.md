# Vendor Handoff Package — what FRP shops actually need

The single most-overlooked truth: **FRP shops do not read textures from your 3D file. They hand-paint everything.** Your handoff package must include geometry + colour reference + paint spec — not just the OBJ.

---

## What FRP fabricators actually do (per the cookbook)

1. Take your **OBJ or STL** → CNC-mill a foam master at 1:1 scale (or 3D-print one for smaller pieces)
2. Hand-refine the master (sand, fill, smooth) — your smooth digital mesh saves them hours here
3. Mold the master with fiberglass + gel coat
4. Lay up the actual FRP shell inside the mold
5. **Hand-paint** the surface based on **colour reference photos and Pantone codes you provide**
6. Apply topcoat (matte/gloss/UV-resistant)

Step 5 is the painter's job. They look at your reference images and your paint spec sheet, mix paint accordingly, and apply with airbrush/spray gun/brush. They do **not** open the 3D file in Blender, they do **not** read embedded textures, they do **not** unwrap UVs.

This means your handoff must include:
1. Geometry the CNC machine can read (OBJ, STL)
2. Photographs of what the painter should match
3. Pantone or RGB/hex codes per region (e.g. "head: PMS 365C / RGB 168 200 128")

---

## The complete handoff folder structure

```
{character}_v{N}_handoff/
├── geometry/
│   ├── {name}.obj             ← primary, for CNC foam carve
│   ├── {name}.stl             ← backup, for 3D-print master
│   ├── {name}.glb             ← optional, for client preview only
│   └── raw.glb                ← original AI output (audit trail; has Rodin textures embedded)
├── color/
│   ├── color_spec.md          ← Pantone-equivalent paint sheet (THE key file)
│   ├── colored_front.png      ← painter's primary reference
│   ├── colored_back.png
│   ├── colored_left.png
│   ├── colored_right.png
│   └── close_up_*.png         ← cropped sections for tricky areas
├── original_references/
│   ├── front.{jpg|png}        ← the 4 source images you started with
│   ├── back.{jpg|png}
│   ├── left.{jpg|png}
│   └── right.{jpg|png}
├── fabrication_notes.txt      ← one-page brief covering geometry + FRP specs + mold strategy
└── metadata.json              ← machine-readable record of pipeline + dimensions
```

Zip this folder and send to the vendor.

---

## color_spec.md — the paint reference sheet

This is the most valuable single file in the handoff. It tells the painter exactly what to mix and where to apply it.

### Template

```markdown
# Paint Specification — {character}

Final installation height: {1.1 m / 1.5 m / 1.8 m / 2.0 m}
Finish: {matte / satin / gloss}
UV-resistant topcoat: {yes / no — outdoor or indoor display}

## Color regions

| Region | Description | Pantone (approx) | RGB | Hex | Reference image |
|---|---|---|---|---|---|
| Head + body | Light green main body | PMS 365C | 168, 200, 128 | #A8C880 | colored_front.png |
| Cheeks | Pink cheek circles | PMS 196C | 245, 176, 176 | #F5B0B0 | colored_front.png |
| Eyes | Solid black with single white highlight dot | n/a — black | 30, 30, 30 | #1E1E1E | colored_front.png |
| Mouth outline | Black | — | 30, 30, 30 | #1E1E1E | colored_front.png |
| Tongue | Pink interior of mouth | PMS 196C | 245, 176, 176 | #F5B0B0 | colored_front.png |
| Cheek dashes | Three small black dashes per cheek | — | 30, 30, 30 | #1E1E1E | colored_front.png |
| Head bun | Yellow bread/bun shape on top of head | PMS 7404C | 245, 196, 74 | #F5C44A | colored_front.png |
| Bun scoring lines | Orange diagonal lines on the buns | PMS 1505C | 232, 144, 32 | #E89020 | close_up_bun.png |
| Held bun | Same yellow as head bun | PMS 7404C | 245, 196, 74 | #F5C44A | colored_front.png |
| Body bun-shell | Orange shell on lower body (back side) | PMS 1505C | 232, 144, 32 | #E89020 | colored_back.png |
| Lattice on bun-shell | Yellow grid pattern over the orange shell | PMS 7404C | 245, 196, 74 | #F5C44A | colored_back.png |
| Belly area | Cream/beige round area on front torso | PMS 7401C | 240, 230, 204 | #F0E6CC | colored_front.png |
| Plaster on back | Yellow band-aid lower-right of bun-shell | PMS 7404C | 245, 196, 74 | #F5C44A | colored_back.png + close_up_plaster.png |
| Plaster pad | Lighter cream rectangle in centre of plaster | PMS 7401C lighter | 250, 240, 210 | #FAF0D2 | close_up_plaster.png |
| Belly "6" curl | Black curl/squiggle on belly | — | 30, 30, 30 | #1E1E1E | close_up_belly.png |
| Feet | Same green as body | PMS 365C | 168, 200, 128 | #A8C880 | colored_front.png |

## Notes for the painter

- The eyes have **white highlights** (single dot in upper-left of each eye). Reference the front photo.
- The cheek dashes are **three short parallel lines** (Ⅲ pattern) — not a single block.
- The body bun-shell **lattice grooves are 3D relief** in the model — paint the orange first, then highlight the lattice ridges with yellow.
- The "6" on the belly is **NOT 3D modelled** — paint it on as a flat curl per the close-up reference.
- Final colour palette per the original reference photos in `/original_references/`.
```

### How to derive this from a real character

If the user has Pantone codes already → use them directly. Otherwise:

1. Use the textured raw.glb to render colour-preview images per region
2. Sample colours from the textures with a color picker (or ask the user to confirm hex values from the reference photos)
3. Look up the closest Pantone equivalent (Pantone Color Finder online, or shop's colour fan deck)

For Tadaland's mall mascots specifically, ask Jack if there's an existing brand-book Pantone palette to align with.

---

## What the colour-preview renders should show

Render the **textured raw.glb** (not the smoothed v3) in Eevee with proper lighting. Five views at 1280×1280, transparent background, eye-level perspective:

```python
import bpy, math
from mathutils import Vector

# Eevee with multi-light setup for color preview
scene = bpy.context.scene
scene.render.engine = 'BLENDER_EEVEE_NEXT'
scene.render.resolution_x = 1280; scene.render.resolution_y = 1280
scene.render.film_transparent = True

# Multi-light setup
def add_sun(name, loc, rot, energy):
    d = bpy.data.lights.new(name, type='SUN'); d.energy = energy
    o = bpy.data.objects.new(name, d); scene.collection.objects.link(o)
    o.location = loc; o.rotation_euler = rot
add_sun("Key", (4, -4, 6), (math.radians(45), 0, math.radians(-30)), 4)
add_sun("Fill", (-4, -2, 4), (math.radians(60), 0, math.radians(45)), 2)
add_sun("Back", (0, 6, 5), (math.radians(-30), 0, math.radians(180)), 3)

# Soft white world background
world = scene.world
world.use_nodes = True
bg = world.node_tree.nodes.get("Background")
bg.inputs["Color"].default_value = (0.95, 0.95, 0.95, 1.0)
bg.inputs["Strength"].default_value = 0.6

cam = bpy.data.objects["Camera"]; scene.camera = cam
cz = 0.55; dist = 1.6

views = {
    "front": (Vector((0, -dist, cz)),                     (math.radians(90), 0, 0)),
    "back":  (Vector((0,  dist, cz)),                     (math.radians(90), 0, math.radians(180))),
    "left":  (Vector((-dist, 0, cz)),                     (math.radians(90), 0, math.radians(-90))),
    "right": (Vector((dist, 0, cz)),                      (math.radians(90), 0, math.radians(90))),
    "persp": (Vector((dist*0.7, -dist*0.7, cz + 0.15)),   (math.radians(78), 0, math.radians(-45))),
}
for label, (loc, rot) in views.items():
    cam.location = loc; cam.rotation_euler = rot
    scene.render.filepath = str(out_dir / f"colored_{label}.png")
    bpy.ops.render.render(write_still=True)
```

---

## Why the smoothed v3 doesn't have textures

The voxel remesh + smoothing pipeline destroys the original UV mapping that came with the Rodin GLB. So the v3 OBJ/STL/GLB files have no embedded textures. This is **fine for fabrication** because:

1. The CNC foam carve only uses geometry (no texture needed)
2. The FRP painter works from your `colored_*.png` references + `color_spec.md`, not from the file's embedded textures

If you want preview renders with colour, render from `raw.glb` (which preserves Rodin's PBR textures). That's why we keep `raw.glb` in the handoff package.

---

## Confirm format expectations with the FRP shop

Different shops prefer different formats:

| Shop type | Preferred format | Why |
|---|---|---|
| Most HK FRP shops (Tadaland's typical vendors) | **OBJ + STL** | Most CAD tools open these; STL for the CNC machine |
| High-end studios with full 3D pipelines | OBJ with materials, sometimes FBX | They might want UV info for digital painting (not common in FRP) |
| Quick-prototype 3D-print shops | STL only | STL is the universal 3D-print format |

Always ask the shop before sending. Some will reject GLB (proprietary), some accept it. OBJ + STL covers 95 % of cases.

---

## Briefing email template

```
Hi [vendor],

Please find attached the digital master for the [Character] mall installation.

Project specs:
- Final height: 1.1 m
- Material: FRP / fibreglass
- Surface finish: matte (or satin/gloss per your call)
- Outdoor exposure: no (indoor mall)
- Quantity: 1 (or however many)
- Delivery deadline: [date]

In the package:
- /geometry/Apollo_mall_v3.obj — primary file for CNC foam carve
- /geometry/Apollo_mall_v3.stl — backup
- /color/color_spec.md — paint colours per region (Pantone equivalents)
- /color/colored_*.png — painter's reference renders
- /original_references/*.jpg — the original concept photos
- fabrication_notes.txt — full FRP spec (shell thickness, armature, mold strategy, weight estimate)
- metadata.json — machine-readable dimensions and pipeline log

The mesh is watertight (manifold) and scaled at 1:1 (1 Blender unit = 1 metre).
Origin at base centre; Z-up.

Mold strategy: [single-piece / split mold along ...] — see fabrication_notes.txt.

Please confirm receipt and let me know:
1. Any format adjustments needed
2. Estimated material cost + labour
3. Production timeline
4. Whether you'd like the colour spec as Pantone or RAL

Thanks,
[Your name]
```
