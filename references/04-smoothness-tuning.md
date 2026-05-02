# Surface Smoothness Tuning Playbook

The single hardest knob in this pipeline. AI-gen meshes have noise. FRP fabrication needs smoothness. But aggressive smoothing destroys designed surface detail (lattice, scoring, eye/mouth relief). This file documents the verified knob settings and tradeoffs.

---

## Surface smoothness is a tradeoff, not a tuning

You can have **a perfectly smooth body** OR you can have **fine designed surface details preserved**. Not both, unless you use vertex-group regional smoothing (advanced).

For mall installation FRP, **smoother is always better** — the FRP shop spends less time hand-sanding, primer doesn't pool, and paint goes on cleaner. Designed lattice grooves (≥ 5 mm wide) survive smooth pipelines because they're big features.

What you lose with aggressive smoothing: small surface decals (logos, text, thin curves), micro-relief like fingerprints/wrinkles, sharp creases. Those are fine to lose at this scale because the FRP shop hand-paints decals.

---

## The three smoothness pipelines (verified)

### Pipeline A — "Preserve AI detail" (light)

Use when the user wants every AI-generated feature kept (e.g. demo prototype, tight-deadline iteration before committing to fab).

```python
# Pipeline A: light voxel + minimal smoothing
rm = obj.modifiers.new("R", 'REMESH')
rm.mode = 'VOXEL'; rm.voxel_size = 0.002    # 2 mm
rm.use_smooth_shade = True
bpy.ops.object.modifier_apply(modifier=rm.name)

sm = obj.modifiers.new("S", 'CORRECTIVE_SMOOTH')
sm.iterations = 5; sm.smooth_type = 'LENGTH_WEIGHTED'
bpy.ops.object.modifier_apply(modifier=sm.name)

ls = obj.modifiers.new("L", 'LAPLACIANSMOOTH')
ls.iterations = 2; ls.lambda_factor = 0.5; ls.use_volume_preserve = True
bpy.ops.object.modifier_apply(modifier=ls.name)

# Decimate to ~400k if needed
bpy.ops.object.shade_smooth()
```

**Result**: ~400k–600k polys, lattice/scoring grooves preserved, but visible voxel-grid micro-noise on smooth surfaces.

### Pipeline B — "Fabrication-grade smooth" (recommended for FRP)

Use for any piece committed to FRP fabrication. Glass-smooth body + head, lattice / scoring still visible as designed feature.

```python
# Pipeline B: voxel @ 1.5 mm + heavy smoothing + Subsurf 1
rm = obj.modifiers.new("R", 'REMESH')
rm.mode = 'VOXEL'; rm.voxel_size = 0.0015    # 1.5 mm
rm.use_smooth_shade = True
bpy.ops.object.modifier_apply(modifier=rm.name)

# First Smooth pass on the dense voxel mesh
sm1 = obj.modifiers.new("S1", 'SMOOTH')
sm1.iterations = 25; sm1.factor = 0.5
bpy.ops.object.modifier_apply(modifier=sm1.name)

# Decimate to manageable size before more smoothing (avoids Blender crash on heavy ops)
dec = obj.modifiers.new("Dec", 'DECIMATE')
dec.ratio = 200_000 / len(obj.data.polygons)
bpy.ops.object.modifier_apply(modifier=dec.name)

# Second Smooth pass
sm2 = obj.modifiers.new("S2", 'SMOOTH')
sm2.iterations = 30; sm2.factor = 0.5
bpy.ops.object.modifier_apply(modifier=sm2.name)

# Volume-preserving Laplacian — final softener
ls = obj.modifiers.new("L", 'LAPLACIANSMOOTH')
ls.iterations = 5; ls.lambda_factor = 1.0; ls.use_volume_preserve = True
bpy.ops.object.modifier_apply(modifier=ls.name)

# Subsurf 1 — Catmull-Clark glass smoothness
ss = obj.modifiers.new("Subsurf", 'SUBSURF')
ss.levels = 1
bpy.ops.object.modifier_apply(modifier=ss.name)

bpy.ops.object.shade_smooth()
```

**Result**: ~1M+ polys, glass-smooth body, lattice fully preserved, no voxel grid noise. Use this as the default for all fabrication-bound runs.

### Pipeline C — "Hero piece" (max smooth, slow, big files)

Only for ≥ 1.5 m signature pieces. Subsurf level 2 explodes poly count to 5–10 M.

```python
# Pipeline C: tight voxel + heavy smoothing + Subsurf 2
rm.voxel_size = 0.001    # 1 mm
# ... same chain as B ...
ss.levels = 2            # Catmull-Clark x2
```

**Result**: 5M+ polys, mirror-smooth surface, OBJ files 200+ MB. Use sparingly; mostly overkill.

---

## When you see "grid-like surface texture"

Diagnostic checklist:
1. **Render in Workbench + cavity shading** — does the grid pattern survive? If yes → real geometry. If no → cavity shading is amplifying micro-relief that isn't actually there.
2. **Identify pattern type**:
   - **Cubic / terraced grid** → voxel remesh tessellation. Fix: smaller voxel size + more smoothing iterations + Subsurf.
   - **Linear stripes / loops** → topology lines from decimation or Quadriflow. Fix: re-run decimation with `Planar` mode or skip Quadriflow.
   - **Random lumpiness** → original AI-gen noise survived all smoothing. Fix: run Pipeline B from `raw.glb` again with more Smooth iterations.
3. **Confirm at fabrication scale**: render with flat shading + studio lighting, no cavity overlay. The FRP shop will see this version, not the cavity-amplified one.

---

## Knob reference card

| Modifier | Knob | Range | Effect |
|---|---|---|---|
| **REMESH** (voxel mode) | `voxel_size` | 0.001–0.008 m | Smaller = preserves more detail, more polys, slower |
| **SMOOTH** (basic) | `iterations` | 0–50 | Per-iteration averaging; **best for killing voxel grid noise** |
| **SMOOTH** | `factor` | 0–1 | Strength per iteration. 0.5 is safe; 1.0 can collapse mesh |
| **CORRECTIVE_SMOOTH** | `iterations` | 0–60 | Tries to preserve volume better than basic Smooth; **best for general feature softening** |
| **CORRECTIVE_SMOOTH** | `smooth_type` | LENGTH_WEIGHTED / SIMPLE | LENGTH_WEIGHTED preserves volume better |
| **LAPLACIANSMOOTH** | `iterations` | 0–10 | Volume-preserving smooth |
| **LAPLACIANSMOOTH** | `lambda_factor` | 0–1 | Smoothing strength per iteration. 1.0 = max |
| **LAPLACIANSMOOTH** | `use_volume_preserve` | True/False | Always True for FRP work |
| **SUBSURF** | `levels` | 0–3 | Catmull-Clark; level 1 doubles polys; level 2 quadruples |
| **DECIMATE** | `ratio` | 0–1 | Target poly ratio; 0.5 = halve |

### Smooth modifier vs Corrective Smooth — when to use each

| Use case | Modifier |
|---|---|
| Killing voxel-grid micro-noise on smooth surfaces | **SMOOTH** (basic) |
| General feature softening on lumpy AI mesh | **CORRECTIVE_SMOOTH** |
| Final volume-preserving polish | **LAPLACIANSMOOTH** with `use_volume_preserve=True` |
| Cleaning up after Decimate | **CORRECTIVE_SMOOTH** with low iterations (3–5) |
| Hero glass-smooth finish | **SUBSURF** level 1 (after smoothing chain) |

---

## Quadriflow — when it works, when it silently fails

Quadriflow (in `bpy.ops.object.quadriflow_remesh`) produces flowing quad topology — much cleaner than voxel for re-topology purposes.

### Prerequisites (all must be true)
1. Mesh must be **manifold** (no non-manifold edges)
2. Face normals must be **consistent** (`bpy.ops.mesh.normals_make_consistent(inside=False)`)
3. Source poly count should be **< 500 k** (silently fails on very high counts)

### Verified parameters (Blender 4.x)

```python
bpy.ops.object.quadriflow_remesh(
    target_faces=150_000,
    use_mesh_symmetry=False,
    use_preserve_sharp=True,
    use_preserve_boundary=True,
    smooth_normals=True,
    mode='FACES'
)
```

⚠️ Older guides reference `use_mesh_curvature` — that parameter was **removed in Blender 4.x**. If your code throws "keyword 'use_mesh_curvature' unrecognized", you're using an old Blender 2.x reference.

### When Quadriflow silently fails

If polycount stays the same after the call AND you see warning `"QuadriFlow: The mesh needs to be manifold and have face normals that point in a consistent direction"` → it didn't run.

**Verified workaround for our pipeline**: skip Quadriflow entirely. The voxel @ 1.5 mm + Smooth + Subsurf chain (Pipeline B above) gives equivalent or better results without the Quadriflow gotchas.

---

## When to use Subdivision Surface (Subsurf)

Subsurf is the cleanest "free smoothness" upgrade. It applies Catmull-Clark subdivision on top of the existing topology, producing perfectly smooth surfaces without changing mesh structure.

| Condition | Recommendation |
|---|---|
| Source mesh is clean quads (Rodin v2 native output) | Subsurf level 1 — works perfectly |
| Source mesh is voxel-remeshed (100% quads but with grid pattern) | Subsurf level 1 after Smooth modifier — kills grid pattern |
| Source mesh is triangulated (decimate output, OBJ import) | Subsurf level 1 still works but quads-only would be better |
| You need surface-perfect smoothness for hero piece | Subsurf level 2 (warning: 4× poly count) |
| Poly budget exceeded | Subsurf level 0 (don't apply); rely on Smooth + Laplacian only |

Always apply Subsurf **at the end** of the pipeline, after Decimate and Smooth chain. Applying it before Decimate just creates polys that get throw away.

---

## The diagnostic-render checklist

Before exporting, render in Workbench cavity-shading + flat-shading and check both:

```python
# Workbench cavity (reveals geometry detail)
scene.render.engine = 'BLENDER_WORKBENCH'
scene.display.shading.show_cavity = True
scene.display.shading.cavity_type = 'WORLD'
# Render front, back, persp

# Then flat shading (what the FRP shop sees)
scene.display.shading.show_cavity = False
# Re-render same views
```

If both look smooth → done. If cavity reveals grid pattern but flat doesn't → fine for FRP (grid won't show through paint). If flat shows visible terraces → re-run smoothing pipeline with more iterations.

---

## Verified case from this skill's history

| Job | Voxel | Smooth chain | Result |
|---|---|---|---|
| Apollo v1 | 4 mm | Corrective × 30 + Lap × 8 + Corrective × 30 + Lap × 6 | Smooth body but **lattice destroyed** |
| Apollo v2 | 2 mm | Corrective × 5 + Lap × 2 | Lattice preserved but **voxel grid visible** |
| **Apollo v3 (final)** | **1.5 mm** | **Smooth × 25 + Decimate + Smooth × 30 + Lap × 5 + Subsurf × 1** | **Glass-smooth + lattice preserved** ✅ |

The lesson: **Pipeline B (1.5 mm voxel + heavy basic-Smooth + Subsurf 1) is the sweet spot for FRP work.** Use it as the default unless the user explicitly wants every AI feature kept.
