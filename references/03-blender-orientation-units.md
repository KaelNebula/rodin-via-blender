# Blender Scene Setup, Units, and Orientation

For fabrication work, units must be **real-world metric** and orientation must be **Z-up, height on Z, front facing -Y**. Get this wrong and the FRP shop's CNC carve will be mis-scaled or rotated.

---

## Scene units setup (do this FIRST, before any modelling)

```
Scene Properties (cone+sphere icon, right sidebar)
  → Units menu
    Unit System: Metric
    Length: Meters
    Unit Scale: 1.0   ← CRITICAL for FRP at 1:1 scale
```

**Why Unit Scale = 1.0**: This makes 1 Blender Unit = 1 metre. A character at `Z = 1.1` is exactly 1.1 m tall. The CNC machine and the FRP factory both work in real metric measurements. If Unit Scale is left at the default (varies), exported STL/OBJ files arrive at the factory at the wrong size.

**For desktop 3D-printing context (different)**: Length: Millimeters, Unit Scale: 0.001. The slicer expects mm. Mall installation uses metres — keep them straight.

### Verify with the viewport overlay

Press `N` in the 3D viewport → Display section → Scale = 1.0 (matches Unit Scale).
In Edit mode → Overlays menu (top-right) → Measurements → check Edge Length to read live dimensions.

---

## Always apply transforms before exporting

Scaling, rotating, or translating an object in Object Mode does **not** update its true mesh dimensions. The model still thinks it's the original size. STL/OBJ exports use the mesh data directly — so if you skip applying, the file goes out at the wrong scale.

```python
import bpy
obj = bpy.context.active_object
bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)
```

Or interactively: `Ctrl + A` → Apply All Transforms.

After applying, dims should match what you see in the N-panel "Item" tab.

---

## Standard orientation convention for fibre fabrication

| Axis | Direction |
|---|---|
| **+Z** | Up (height) |
| **-Z** | Down (toward floor) |
| **-Y** | Front (face direction for characters) |
| **+Y** | Back |
| **+X** | Character's left (viewer's right when looking at front) |
| **-X** | Character's right |

This matches Blender default + the FRP shop's expectation. CNC carving machines also default to Z-up.

### Re-floor and center after scaling

```python
import bpy
obj = bpy.context.active_object
bpy.ops.object.select_all(action='DESELECT')
obj.select_set(True); bpy.context.view_layer.objects.active = obj

# Apply existing transforms
bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)

# Move origin to geometry centre, then to floor
bpy.ops.object.origin_set(type='ORIGIN_GEOMETRY', center='BOUNDS')
obj.location = (0, 0, 0)
bpy.ops.object.transform_apply(location=True)

# Scale uniformly to target height
TARGET_HEIGHT_M = 1.1
sf = TARGET_HEIGHT_M / obj.dimensions.z
obj.scale = (sf, sf, sf)
bpy.ops.object.transform_apply(scale=True)

# Sit on Z=0 (feet on floor)
min_z = min((obj.matrix_world @ v.co).z for v in obj.data.vertices)
obj.location.z -= min_z
bpy.ops.object.transform_apply(location=True)

print("Final dims (m):", tuple(round(d, 3) for d in obj.dimensions))
```

After this, the bounding box should be:
- Z: `[0.000, target_height_m]`
- X: roughly `[-W/2, +W/2]` (centered)
- Y: roughly `[-D/2, +D/2]` (centered, front facing -Y)

---

## OBJ re-import quirks (the gotcha)

⚠️ **Re-imported OBJs frequently come back rotated** — typically with a 90° X rotation baked in, putting height on Y instead of Z.

This is because OBJ has no canonical axis convention. The export uses `forward_axis='NEGATIVE_Y'` and `up_axis='Z'`, but on import the convention can flip depending on the importing tool.

### Symptoms
- `obj.dimensions` shows the largest value on Y instead of Z
- A render from `+Y` shows the character lying down or on its side
- The bounding box Y extends from `-1.1, 0` instead of Z

### Verified fix (when this happens)

```python
import bpy, math
obj = bpy.data.objects["<character>"]
bpy.ops.object.select_all(action='DESELECT')
obj.select_set(True); bpy.context.view_layer.objects.active = obj

# Bake any existing transforms
bpy.ops.object.transform_apply(location=True, rotation=True, scale=True)

# Determine which axis has the height
dims = obj.dimensions
if dims.y > dims.z:   # height on Y instead of Z
    bpy.ops.transform.rotate(value=math.radians(90), orient_axis='X', orient_type='GLOBAL')
    bpy.ops.object.transform_apply(rotation=True)

# If still off, try +90 again or -90
# After fix, re-floor:
bpy.ops.object.origin_set(type='ORIGIN_GEOMETRY', center='BOUNDS')
obj.location = (0, 0, 0); bpy.ops.object.transform_apply(location=True)
min_z = min((obj.matrix_world @ v.co).z for v in obj.data.vertices)
obj.location.z -= min_z
bpy.ops.object.transform_apply(location=True)
```

### Better: prefer GLB over OBJ for re-imports

GLB has a canonical glTF axis convention (Y-up, but Blender's importer auto-converts to Z-up correctly). If you exported as GLB, re-importing preserves orientation.

For Apollo and similar workflows: keep `raw.glb` as the canonical re-import source. Only use OBJ for the FRP shop's CNC pipeline.

---

## Verify orientation with a render before continuing

After any re-import or rotation operation, do a quick screenshot from `-Y` (camera looking at the character's front):

```python
from mathutils import Vector
import math
cam = bpy.data.objects["Camera"]
cam.location = Vector((0, -1.8, 0.55))
cam.rotation_euler = (math.radians(90), 0, 0)
bpy.context.scene.render.filepath = "/tmp/orient_check.png"
bpy.ops.render.render(write_still=True)
```

If the render shows the character standing up facing the camera → orientation is correct.
If it shows the character lying down or rotated → fix orientation, re-render, re-verify.

This 10-second check saves hours of debugging downstream when modelling decals or computing undercuts (which depend on the +Y / +Z convention).

---

## Importing mixed-scale assets

If you import a 3D model from another tool (Sketchfab, Substance Painter, Hyper3D), verify scale immediately with a known reference:

```python
# Drop a 1m cube next to the imported model
bpy.ops.mesh.primitive_cube_add(size=1.0, location=(2, 0, 0.5))
```

If your imported character looks tiny next to the cube → scale was off (probably mm-vs-m mismatch). Scale 1000× and re-check.

---

## Selection-only export (avoid exporting reference cubes)

```python
bpy.ops.wm.obj_export(filepath=str(job_dir / f"{name}.obj"),
    export_selected_objects=True,    # ← only the selected mesh
    forward_axis='NEGATIVE_Y',
    up_axis='Z')
```

If `export_selected_objects=False`, you may accidentally include hidden reference cubes, lights, cameras, or other meshes — which then arrive at the factory inside the file and contaminate the CNC carve.

---

## Quick reference card

| Task | Setting |
|---|---|
| Scene Unit System | Metric |
| Scene Length | Meters |
| Scene Unit Scale | 1.0 (= 1 BU per metre) |
| Up axis | Z |
| Forward axis | -Y (character faces -Y) |
| Apply transforms before export | `Ctrl+A` → All |
| Verify orientation after import | Render from -Y, confirm character standing |
| Re-import format preference | GLB > OBJ (axis convention preserved) |
| Export with selection-only | Always check this box |
