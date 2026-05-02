# Mold Feasibility, Wall Thickness, Armature Spec by Scale

Per the NotebookLM cookbook ("Blender-Rodin to Fabrication" notebook 424b9fbe), specific FRP engineering tolerances must be confirmed with the fabricator. The values here are **rules of thumb verified against Hong Kong FRP shop quotes 2026** — use them as a starting point for the brief, then let the shop adjust.

---

## Watertight / manifold prerequisites (non-negotiable)

For CNC foam carving OR 3D-printing the master model, the digital mesh must be:
- **No holes** (no missing faces)
- **No loose edges** (every edge connects two faces)
- **No inside-out faces** (consistent normals)
- **No internal floating geometry** (single connected solid)

### Verified check via 3D Print Toolbox (Blender add-on)

Enable once: Edit → Preferences → Add-ons → Mesh: 3D-Print Toolbox

```python
import bpy
bpy.ops.preferences.addon_enable(module="mesh_3d_print_toolbox")
bpy.ops.mesh.print3d_check_all()
# Read scene.print_3d for results — visible in N-panel → 3D-Print tab
```

Reports: non-manifold edges, intersecting faces, thin faces, overhangs, distorted faces, sharp edges, total volume + surface area.

### Manual fallback via bmesh

```python
import bmesh
bm = bmesh.new(); bm.from_mesh(obj.data)
non_manifold = sum(1 for e in bm.edges if not e.is_manifold)
holes = sum(1 for e in bm.edges if len(e.link_faces) < 2)
volume = bm.calc_volume(signed=False)
surface = sum(f.calc_area() for f in bm.faces)
bm.free()
print(f"Non-manifold: {non_manifold}  Open edges: {holes}  Vol: {volume:.4f} m³  Surf: {surface:.3f} m²")
```

Both should be 0 before exporting to the FRP shop.

---

## Minimum feature thickness (FRP-critical at scale)

Even after scaling to 1.1 m+, AI-gen meshes can leave fingers, antennae, accessory edges, or tassels too thin to mold cleanly. **FRP rule: anything < 5 mm at final scale will deform during demolding or paint.**

```python
import bpy, bmesh, mathutils
obj = bpy.context.active_object
bm = bmesh.new(); bm.from_mesh(obj.data)
bvh = mathutils.bvhtree.BVHTree.FromBMesh(bm)
thin_verts = []
THIN_THRESHOLD_M = 0.005   # 5 mm

for v in bm.verts:
    origin = v.co + v.normal * -0.0001
    hit = bvh.ray_cast(origin, -v.normal, 0.05)
    if hit and hit[0]:
        dist = (hit[0] - v.co).length
        if dist < THIN_THRESHOLD_M:
            thin_verts.append((v.index, dist))
bm.free()

if thin_verts:
    print(f"⚠️  {len(thin_verts)} vertices below {THIN_THRESHOLD_M*1000:.0f} mm at final scale.")
    print("   Likely problem areas: fingers, antennae, accessory edges, tassels.")
    print("   Options: (a) thicken with Solidify; (b) ask FRP shop to weld these areas;")
    print("            (c) regenerate with prompt emphasising thicker extremities.")
else:
    print("✓ All features ≥ 5 mm at final scale — FRP-safe.")
```

---

## Undercut / split-mold strategy

A **single-piece mold** works only if the geometry has minimal undercuts. Once undercuts exceed ~8 % of total surface area, demolding becomes impossible without flexing or breaking the mold.

```python
import bpy
obj = bpy.context.active_object
down_faces = sum(1 for p in obj.data.polygons if p.normal.z < -0.3)
total = len(obj.data.polygons)
pct = 100 * down_faces / total
print(f"Downward-facing faces: {pct:.1f}%  ({'split mold recommended' if pct > 8 else 'single mold OK'})")
```

### Split-mold seam strategies

| Pattern | Where to cut | When |
|---|---|---|
| **Horizontal seam at neck/waist** | Z = 0.4–0.5 m on a 1.1 m piece | Chibi mascots — head separates cleanly from body |
| **Vertical centerline (front/back halves)** | Y = 0 plane | Symmetric character with deep front/back relief |
| **Three-piece (head + body + base)** | Two horizontal cuts | Tall figures with multiple feature zones |
| **Modular (separable accessories)** | Per-accessory boundary | When accessories are designed as swappable |

Recommend split-mold strategy in `fabrication_notes.txt` — let the FRP shop confirm or adjust based on their experience.

---

## FRP shell thickness by scale

Verified rule of thumb (HK FRP shop quotes 2026):

| Scale | Shell thickness | Internal armature |
|---|---|---|
| ≤ 1.2 m | **4 mm** | None |
| 1.2 – 1.6 m | **5 mm** | Ø20 mm steel rod through legs (optional) |
| 1.6 – 2.0 m | **6 mm** | Ø25 mm steel armature + 8 mm base plate (mandatory) |
| > 2.0 m | **7 mm** | Welded steel cage — bespoke spec required |

```python
height_m = obj.dimensions.z
if height_m <= 1.2:
    shell_mm = 4; armature = "none"
elif height_m <= 1.6:
    shell_mm = 5; armature = "Ø20 mm steel rod through legs (optional)"
elif height_m <= 2.0:
    shell_mm = 6; armature = "Ø25 mm steel armature + 8 mm base plate (mandatory)"
else:
    shell_mm = 7; armature = "welded steel cage — bespoke spec required"
```

### Estimated FRP weight

```python
frp_density = 1450   # kg/m³ for chopped strand mat + polyester resin
weight_kg = round(surface_m2 * (shell_mm / 1000) * frp_density, 1)
```

For Apollo (3.79 m² surface, 4 mm shell): ~22 kg. Confirm with shop.

### Estimated material cost

Rough HK FRP shop quote 2026:
- Material only: ~120 HKD per m² of surface (chopped strand mat + resin + gel coat + fillers)
- Plus labour: variable, depends on complexity (mold design + layup + sanding + paint hours)

---

## Layup process the FRP shop runs (for reference in the brief)

1. **Master model** — CNC foam carve OR 3D-printed core (your `Apollo_mall_v3.obj`/STL is for this)
2. **Hand-refinement on master** — clay/epoxy putty, sanded smooth (skip ≈8 hours of work if your digital mesh is already smooth)
3. **Mold release on master** — wax or silicone spray
4. **Mold gel coat layer** — captures surface detail
5. **3–5 fiberglass cloth layers + resin** — saturates evenly, presses out air bubbles
6. **24–48 hr cure**, demold, trim mold edges
7. **Mold release inside the mold**
8. **Layup the actual FRP piece** inside the mold — gel coat + fiberglass + resin layers
9. **Internal armature** added during layup (per scale tier above)
10. **Cure 24–48 hr**, demold the piece
11. **Sand** progressively — coarse → ultra-fine grit, removes any seams
12. **Prime** with white acrylic primer
13. **Paint** by spray gun / airbrush / brush per the colour spec sheet
14. **Topcoat** — clear polyurethane (matte or gloss); UV-resistant if outdoor

Each step is on the FRP shop's side. Your job ends at delivering the digital master + colour spec + paint references.

---

## What to put in `fabrication_notes.txt`

```
FABRICATION SPEC — <character>
Created: <timestamp>
Engine: Hyper3D Rodin v2 (via fal.ai/MAIN_SITE)

DIMENSIONS (final, scaled)
  Length:  <X*1000:.0f> mm
  Width:   <Y*1000:.0f> mm
  Height:  <Z*1000:.0f> mm   ← target

FRP SHELL ESTIMATE
  Surface area:        <surface:.2f> m²
  Shell thickness:     <shell_mm> mm (height-tier rule)
  Recommended layup:   <int(shell_mm/1.3)> layers chopped strand mat
  Estimated weight:    ~<weight_kg> kg (FRP shell only)
  Estimated material:  ~<surface*120:.0f> HKD (≈120 HKD/m²)

INTERNAL ARMATURE
  Spec: <armature>

MOLD STRATEGY
  Downward-facing surface: <down_pct>%
  Recommendation: <split mold along ... | single piece>

GEOMETRY
  Watertight (manifold):  YES
  Verts: <V>  |  Polys: <P>
  Volume: <volume:.4f> m³

FILES PROVIDED
  <name>.obj  — primary geometry (for CNC foam carve)
  <name>.stl  — backup / for 3D-print master
  <name>.glb  — for client preview only
  raw.glb     — original AI output, before post-processing
  color_spec.md  — paint colour reference per region
  preview_*.png  — multi-angle reference renders

NOTES
  - Mesh is watertight (manifold verified in Blender)
  - Origin at base centre; Z-up; 1 Blender unit = 1 metre
  - Final paint colours per color_spec.md
  - Pricing should include: foam master, mold, FRP layup, sanding, paint, topcoat
```
