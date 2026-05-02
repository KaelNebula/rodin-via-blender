# Adding Relief Decals to Existing Meshes

When AI generation drops or smooths out designed surface decals (logos, patches, numbers, plasters, scoring marks), you have three strategies. This file documents the parametric Blender workflow for the cases where you want them as **3D relief geometry** rather than hand-paint.

---

## Decision tree — should you model it in 3D, or hand-paint?

```
Is the decal a thin, painted-on detail (text, single curves, fine logos)?
├── YES → Hand-paint at finish stage. See 07-vendor-handoff.md.
│         Crisper at 1.1m+ scale than 3D-extruded text. Cheaper too.
│
└── NO → Is it a chunky raised feature (band-aid, badge, button, embossed shape)?
         ├── YES → Model as 3D relief (this file).
         └── MAYBE → Render both, show user, let them pick.
```

Default toward **hand-paint** for anything thinner than 5 mm at fabrication scale or that contains text/numerals. Default toward **3D relief** for everything chunkier.

---

## The parametric decal workflow (verified)

1. **Build decal as parametric mesh** at origin (Plane / Bezier / Curve)
2. **Bevel corners** (rounded shapes look right)
3. **Solidify** (give it 3 mm physical thickness)
4. **Edge bevel** (soften sharp edges)
5. **Subsurf** level 1 (smooth profile)
6. **Rotate** so its face normal points outward (e.g. +Y for back-shell)
7. **Translate** to position floating ~5 mm outside the target body surface
8. **Force depsgraph update**: `bpy.context.view_layer.update()` (CRITICAL — without this, matrix_world doesn't reflect new location)
9. **Subdivide** the decal mesh enough times that shrinkwrap has resolution to follow surface curvature
10. **Shrinkwrap** with `wrap_method='NEAREST_SURFACEPOINT'`, offset 0.0015 m
11. **Solidify outward** with `offset=1.0` (all thickness goes proud of body)
12. **Bevel + Subsurf** for soft edge profile
13. **Apply all modifiers**
14. **Optional Boolean Union** onto body, OR keep as separate object for swappable mold

---

## Worked example — rounded-rectangle plaster (band-aid)

```python
import bpy, bmesh, math
from mathutils import Vector

# Identify Apollo (or any body mesh)
body = bpy.data.objects["<body_name>"]

# 1. Build a 80×40mm rounded-rect plaster
bpy.ops.mesh.primitive_plane_add(size=0.080, location=(0, 0, 0))
plaster = bpy.context.active_object
plaster.name = "Plaster"
plaster.scale = (1.0, 0.5, 1.0)   # 80×40 mm
bpy.ops.object.transform_apply(scale=True)

# 2. Subdivide for shrinkwrap fidelity (8 cuts → 9×9 grid)
bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.select_all(action='SELECT')
bpy.ops.mesh.subdivide(number_cuts=8)
bpy.ops.object.mode_set(mode='OBJECT')

# 3. Bevel the 4 corner verts (8mm radius, 4 segments)
me = plaster.data
bm = bmesh.new(); bm.from_mesh(me); bm.verts.ensure_lookup_table()
corners = [v for v in bm.verts if abs(v.co.x) > 0.039 and abs(v.co.y) > 0.019]
bmesh.ops.bevel(bm, geom=corners, offset=0.008, segments=4, profile=0.5, affect='VERTICES')
bm.to_mesh(me); bm.free(); me.update()

# 4. Rotate so face normal points +Y (for back placement); apply
bpy.ops.transform.rotate(value=math.radians(90), orient_axis='X', orient_type='GLOBAL')
bpy.ops.object.transform_apply(rotation=True)

# 5. Position floating just outside back surface
plaster.location = (-0.20, 0.31, 0.14)   # adjust per body geometry
bpy.context.view_layer.update()           # ← CRITICAL: refresh depsgraph

# 6. Verify world position
mw = plaster.matrix_world
verts_world = [mw @ v.co for v in plaster.data.vertices]
print(f"Plaster world Y: [{min(v.y for v in verts_world):.3f}, {max(v.y for v in verts_world):.3f}]")

# 7. Shrinkwrap (NEAREST is lighter than PROJECT; less likely to crash)
sw = plaster.modifiers.new("Shrinkwrap", 'SHRINKWRAP')
sw.target = body
sw.wrap_method = 'NEAREST_SURFACEPOINT'
sw.offset = 0.0015     # 1.5 mm offset outward (sit ON surface, not coincident)
bpy.ops.object.modifier_apply(modifier=sw.name)

# 8. Recalc normals (critical — Solidify direction depends on this)
bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.select_all(action='SELECT')
bpy.ops.mesh.normals_make_consistent(inside=False)
bpy.ops.object.mode_set(mode='OBJECT')

# 9. Solidify outward (offset=+1 → all thickness proud of body)
solid = plaster.modifiers.new("Solidify", 'SOLIDIFY')
solid.thickness = 0.003  # 3mm relief
solid.offset = 1.0
bpy.ops.object.modifier_apply(modifier=solid.name)

# 10. Edge bevel for soft profile
bev = plaster.modifiers.new("Bevel", 'BEVEL')
bev.width = 0.0006; bev.segments = 2; bev.limit_method = 'ANGLE'
bpy.ops.object.modifier_apply(modifier=bev.name)

# 11. Subsurf 1 for smooth shading
ss = plaster.modifiers.new("Subsurf", 'SUBSURF')
ss.levels = 1
bpy.ops.object.modifier_apply(modifier=ss.name)

bpy.ops.object.shade_smooth()

# 12. Optional: Boolean Union onto body
# bpy.ops.object.select_all(action='DESELECT')
# body.select_set(True); bpy.context.view_layer.objects.active = body
# bool_mod = body.modifiers.new("Bool", 'BOOLEAN')
# bool_mod.operation = 'UNION'
# bool_mod.solver = 'EXACT'   # 'FAST' is buggy on dense meshes
# bool_mod.object = plaster
# bpy.ops.object.modifier_apply(modifier=bool_mod.name)
# bpy.data.objects.remove(plaster, do_unlink=True)
```

---

## Bezier curve workflow — for shapes like "6", "★", "♥"

For thin curved shapes that are too organic for a Plane:

```python
import bpy
# Add Bezier curve and shape it
bpy.ops.curve.primitive_bezier_curve_add(location=(0, 0, 0))
curve = bpy.context.active_object
curve.name = "Curve_6"

# Edit the curve in Edit mode to draw a "6" or other shape
# Programmatically: set spline points
spline = curve.data.splines[0]
# ... add more bezier points to draw the shape

# Bevel the curve to give it tube thickness
curve.data.bevel_depth = 0.002      # 2 mm tube radius
curve.data.bevel_resolution = 4

# Convert to mesh
bpy.ops.object.convert(target='MESH')

# Continue with Shrinkwrap → Boolean as above
```

---

## Shrinkwrap method choice

| Method | When to use | Crash risk |
|---|---|---|
| **NEAREST_SURFACEPOINT** | Default. Convex regions. Cheap, lightweight. | Low |
| **PROJECT** with single axis | Need controlled directional projection (e.g. flat decal onto a complex curve) | Medium — Blender may crash on dense target meshes |
| **NEAREST_VERTEX** | Sparse target mesh; less accurate but very fast | Low |
| **TARGET_PROJECT** | Decal verts have UVs that map to body UVs (rare for our use) | Low |

⚠️ **Verified Blender crash**: applying Shrinkwrap with PROJECT mode on a 600k-poly target with project_limit caused an MCP communication error and partial scene reset (verified Apollo session 2026-05). Workaround: use NEAREST_SURFACEPOINT, or first decimate the target temporarily.

---

## The position-iteration loop

You can't get the position right on the first try. Plan for 3–5 iterations with screenshots between each:

```
1. Place decal at estimated coordinates
2. Render back view + 3/4 view via Workbench cavity shading
3. Show user; ask "is the position correct?"
4. User says "move 5cm right" / "lower" / "looks good"
5. Adjust location → re-render → confirm
6. Once locked: apply Solidify, edge bevel, Subsurf, Boolean
```

Don't apply destructive modifiers until position is locked. Solidify in particular is hard to undo cleanly.

---

## Position helper — finding "right bottom of back" generically

```python
import bpy
body = bpy.data.objects["<body_name>"]
mw = body.matrix_world
verts_world = [(mw @ v.co) for v in body.data.vertices]

# Find lower-right back region
back_lower_right = [v for v in verts_world
                    if v.y > 0.05         # back hemisphere (+Y)
                    and v.z < 0.25        # lower body
                    and v.x < -0.10]      # viewer's right when facing back (-X)

if back_lower_right:
    cx = sum(v.x for v in back_lower_right) / len(back_lower_right)
    cy = sum(v.y for v in back_lower_right) / len(back_lower_right)
    cz = sum(v.z for v in back_lower_right) / len(back_lower_right)
    print(f"Lower-right back centroid: ({cx:.3f}, {cy:.3f}, {cz:.3f})")
    # Use this as the initial decal position
```

Adjust the filter coordinates per character (the body's bounding box and proportions vary).

---

## Boolean Union — solver choice and pitfalls

| Solver | When to use | Notes |
|---|---|---|
| **EXACT** | Default. Robust on smooth meshes. | Slower but reliable |
| **FAST** | Simple geometry, no thin features | Frequently produces non-manifold output on dense AI meshes |

After Boolean Union:
1. Manifold check the result (`nm == 0, holes == 0`)
2. If non-manifold appears → Boolean Union failed silently. Undo and re-try with EXACT
3. Optional: re-run light Smooth modifier to soften any visible seam at the decal-body junction

---

## Keep separate vs Boolean Union — which for FRP?

**Keep separate** (recommended for swappable items):
- The FRP shop molds the decal as its own small piece
- Painted independently (often a different colour from body)
- Glued onto the body at finish stage
- Allows replacement / swap for refresh campaigns

**Boolean Union** (single-mold piece):
- Saves one mold step
- Decal is permanently part of the body
- Cleaner when decal is supposed to read as integral (e.g. embossed numerals on a sign)

For mall mascot work with branded plasters, badges, or other accent decals, **keep separate** is usually the right call — gives the brand team flexibility to refresh decoration without re-molding the whole piece.

---

## After you finish — update this file

If you encounter a new decal shape (e.g. a star, a heart, a custom logo) and dial in working parameters, add a worked example to the bottom of this file. The next run shouldn't have to re-discover what works.
