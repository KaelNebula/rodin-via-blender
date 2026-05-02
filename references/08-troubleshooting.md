# Troubleshooting Catalog

Every failure mode encountered in production, with the verified workaround. Append to this file after every new run.

---

## Generation phase

### "Input buffer contains unsupported image format" (Sharp library)

**Cause**: Hyper3D MAIN_SITE backend rejects the image. Three possible reasons:
1. Hyper3D MAIN_SITE **free-trial keys block image-to-3D entirely**
2. JPGs with CMYK profile or unusual EXIF
3. Path containing colons (`Meshy:Blender Agent`)

**Fix**:
1. Re-encode images to clean RGB PNGs in colon-free `/tmp/clean_<job>/` path
2. If still fails → switch to FAL_AI mode with paid private key, OR fall back to text-to-3D

See `01-image-prep-and-auth.md` for the full re-encoding workflow.

### MCP returns `'NoneType' is not iterable` in FAL_AI mode

**Cause**: Blender MCP plugin's `generate_hyper3d_model_via_images` is broken in FAL_AI mode (sends null URLs to fal.ai).

**Fix**: Bypass the MCP entirely. Use direct curl to `https://queue.fal.run/fal-ai/hyper3d/rodin` with `input_image_urls`. See `01-image-prep-and-auth.md` § "FAL_AI curl bypass".

### HTTP 401 `invalid key credentials` from fal.ai

**Cause**: Key in Blender's `blendermcp_hyper3d_api_key` field is wrong/expired/wrong service.

**Fix**:
1. Run auth probe before any generation: `curl -H "Authorization: Key $KEY" -d '{}' https://queue.fal.run/fal-ai/hyper3d/rodin` → expect 422 (key valid, body bad), not 401
2. If 401 → ask user to fix the key in Blender's BlenderMCP panel and **restart the MCP connection** (toggle Connect button)
3. Verify the key appears in the fal.ai dashboard: https://fal.ai/dashboard/keys

### HTTP 422 `int_from_float` on bbox_condition

**Cause**: `bbox_condition` was `[1, 1, 1.5]` (floats). fal.ai requires integers.

**Fix**: Use integer ratios: `[2, 2, 3]` for 1:1:1.5, `[1, 1, 2]` for 1:1:2, etc.

### HTTP 422 `Value error, string required` on input_image_urls

**Cause**: MCP plugin sent null where a string URL was expected.

**Fix**: Bypass MCP, use curl with explicit URL strings.

### HTTP 404 on raw.githubusercontent.com URLs (anonymous fetch)

**Cause**: Source repo is private. fal.ai workers can't auth with your GitHub token.

**Fix**: Flip the GitHub repo to public. Mall mascot reference photos have no IP confidentiality concern. After flipping, allow ~30 s for the GitHub Varnish CDN to refresh stale 404 cache (or cache-bust with `?v=1`).

### Rodin generates a "slab" / flat horizontal extrusion

**Cause**: Prompt contained the words "holds", "holding", "carrying". Rodin v2 renders these as a flat extruded slab fused to the body.

**Fix**: Remove all "holds"-style words from the prompt. Describe held objects as part of the body silhouette instead: `"with [item] integrated as part of the form"` not `"holding [item]"`.

### Rodin omits small surface decals (logos, "6"-curls, plasters, text)

**Cause**: AI texture resolution can't represent thin decals at typical body scale.

**Fix**: Don't rely on Rodin for these. Either:
1. Hand-paint at finishing stage (Strategy C from `02-generation-recipes.md`) — best for thin/painted-on details
2. Add as 3D relief geometry in Blender (see `05-decal-workflow.md`) — best for chunky raised features

---

## Blender phase

### Re-imported OBJ is rotated / lying on its side

**Cause**: OBJ axis convention inverts on re-import. Y becomes height instead of Z.

**Fix**: See `03-blender-orientation-units.md` § "OBJ re-import quirks". Detect via `obj.dimensions` (largest dim should be Z), rotate ±90° around X to fix, re-floor.

**Better**: prefer GLB over OBJ for re-imports. GLB preserves orientation cleanly.

### Quadriflow silently does nothing

**Cause**: Mesh isn't manifold OR has inconsistent normals OR poly count too high.

**Fix**:
1. Pre-clean with `bpy.ops.mesh.normals_make_consistent(inside=False)` and remove_doubles
2. If poly count > 500k, decimate first to 200k before Quadriflow
3. If still silent, skip Quadriflow → use Pipeline B (voxel + Smooth + Subsurf) which produces equivalent or better results

### Blender MCP timeout / "No data received" / scene reset

**Cause**: Heavy operations (Smooth modifier on 2M+ polys, Shrinkwrap with PROJECT mode on dense target) can timeout the MCP connection. In some cases Blender process restarts and the scene resets to default cube.

**Fix**:
1. Decimate before heavy smoothing (target 200k polys before applying Smooth)
2. Use Shrinkwrap NEAREST_SURFACEPOINT instead of PROJECT
3. Save the Apollo OBJ to disk and re-import after any scene reset
4. Apply transforms / modifiers in smaller chunks via separate `execute_blender_code` calls

### `'Mesh' object has no attribute 'calc_normals_split'`

**Cause**: API removed in Blender 4.x. The newer way is via `bpy.ops.mesh.normals_make_consistent`.

**Fix**: Don't call `calc_normals_split` directly. Use:
```python
bpy.ops.object.mode_set(mode='EDIT')
bpy.ops.mesh.select_all(action='SELECT')
bpy.ops.mesh.normals_make_consistent(inside=False)
bpy.ops.object.mode_set(mode='OBJECT')
```

### Quadriflow rejects keyword `use_mesh_curvature`

**Cause**: Parameter removed in Blender 4.x; older guides reference it.

**Fix**: Drop the parameter. Use only:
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

### Decal won't follow curved surface (Shrinkwrap distortion)

**Cause**: Decal mesh has too few subdivisions to follow curvature; Shrinkwrap can only move existing verts.

**Fix**: Subdivide the decal mesh before applying Shrinkwrap (8 cuts → 9×9 grid usually enough for 80×40 mm decal on 1.1 m body).

### Solidify modifier produces inverted thickness (decal sinks into body)

**Cause**: Face normals on the shrinkwrapped decal point inward instead of outward.

**Fix**:
1. Recalc normals: `bpy.ops.mesh.normals_make_consistent(inside=False)` BEFORE Solidify
2. Set `solid.offset = 1.0` to push thickness all outward (not symmetric)

### `matrix_world` doesn't reflect new `obj.location` value

**Cause**: Blender's depsgraph hasn't refreshed yet after a Python location change.

**Fix**: Force refresh: `bpy.context.view_layer.update()` immediately after setting `obj.location`. Then read `matrix_world` for accurate world coords.

### Boolean Union produces non-manifold output

**Cause**: BOOL_FAST solver buggy on dense AI meshes; BOOL_EXACT failed at a coincident-edge case.

**Fix**:
1. Always use `solver = 'EXACT'` (slower but reliable)
2. Pre-clean both meshes (remove_doubles, recalc_normals) before Boolean
3. After Union: re-check manifoldness; if non-manifold appears, undo and re-try after lightly smoothing the input meshes

---

## Rendering phase

### Eevee render appears too dark / lighting wrong

**Cause**: Default scene has only one light or no world background.

**Fix**: Add multi-light setup (Key + Fill + Back) plus world background:
```python
add_sun("Key", (4, -4, 6), (math.radians(45), 0, math.radians(-30)), 4)
add_sun("Fill", (-4, -2, 4), (math.radians(60), 0, math.radians(45)), 2)
add_sun("Back", (0, 6, 5), (math.radians(-30), 0, math.radians(180)), 3)
world.node_tree.nodes.get("Background").inputs["Strength"].default_value = 0.6
```

### Workbench cavity shading looks like the model has grid noise everywhere

**Cause**: Cavity shading **deliberately exaggerates** micro-surface relief. The grid pattern shown in cavity render is mostly amplification, not what the FRP shop actually sees.

**Fix**: For client/vendor previews, render with **flat shading** (no cavity), Studio matcap. Cavity shading is for diagnostic only.

### Object color (`obj.color`) doesn't appear in Workbench render

**Cause**: `scene.display.shading.color_type` not set to `'OBJECT'`.

**Fix**:
```python
scene.display.shading.light = 'STUDIO'
scene.display.shading.color_type = 'OBJECT'
```

### Camera framing is wrong / object out of view

**Cause**: Camera location/rotation not aligned with object position.

**Fix**: After scaling object to target height, re-set camera:
```python
cz = obj.dimensions.z / 2
dist = max(obj.dimensions) * 1.6
cam.location = Vector((0, -dist, cz))
cam.rotation_euler = (math.radians(90), 0, 0)
```

---

## Output / vendor handoff phase

### v3 GLB has no embedded textures

**Cause**: Voxel remesh + smoothing pipeline destroys the original UV mapping. Subsequent GLB export has no textures.

**Fix**: This is expected. For colour preview, render the **textured raw.glb** (which preserves Rodin's PBR materials). Bundle the renders as `colored_*.png` references in the handoff package. The FRP painter doesn't read embedded textures anyway — they hand-paint from references.

### Empty .mtl file (0 bytes)

**Cause**: OBJ export with no material assigned to mesh.

**Fix**: This is fine for FRP work. The CNC machine doesn't read .mtl. The painter reads `color_spec.md` + reference photos. If the user wants a non-empty .mtl, assign a Principled BSDF material before export.

### FRP shop says "what colour should the X be?"

**Cause**: Handoff package missing `color_spec.md`.

**Fix**: Generate `color_spec.md` per the template in `07-vendor-handoff.md`. Sample colours from the reference photos and provide Pantone-equivalent hex/RGB per region. Bundle close-up renders of tricky areas (e.g. plasters, lattice, decals).

---

## Pipeline / process

### First MCP command silently times out (then subsequent commands work)

**Cause**: Known quirk in ahujasid's BlenderMCP — the first command after a fresh connection sometimes never reaches Blender. Confirmed by ahujasid in the project README ("Sometimes, the first command won't go through but after that it starts working").

**Fix**: If the very first MCP call after starting/reconnecting times out, retry once. Don't spend time debugging unless the second call also fails. Often a cheap pre-flight is worth it: call `mcp__blender__get_scene_info` first as a "warm-up" before any expensive operation.

### MCP keeps dropping connection mid-task

**Cause**: Repeated heavy operations (Quadriflow on huge meshes, Shrinkwrap PROJECT on dense targets, Subdivision Surface on already-large meshes).

**Fix**:
1. Break heavy operations into smaller chunks (separate execute_blender_code calls)
2. Decimate aggressively before any Subsurf or Smooth
3. After any disconnect: re-import from disk, don't try to reconstruct from a half-completed state

### Job folder doesn't exist when trying to write outputs

**Cause**: `mkdir(parents=True, exist_ok=True)` not called, or `job_dir` variable was never set.

**Fix**: Always at start of pipeline:
```python
job_dir = Path(f"~/Desktop/3D_Output/{ts}_{name}").expanduser()
job_dir.mkdir(parents=True, exist_ok=True)
with open("/tmp/.<job>_jobdir", "w") as f:
    f.write(str(job_dir))
```

---

## How to add a new entry

When you encounter a failure not in this catalog:
1. Add a section under the appropriate phase (Generation / Blender / Rendering / Output)
2. Document the **exact error message** (so future runs can grep)
3. State the **verified fix** (not guesses)
4. If the fix took multiple attempts, summarise the dead-ends to save the next person time
