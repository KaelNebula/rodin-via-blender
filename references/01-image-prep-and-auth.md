# Image Preparation, Hosting, and Auth

The single most common failure path in this pipeline is **the generation never starts** — because of an image format error, a bad path, an invalid auth key, or the free-trial limitation. This file documents every variant and the verified fix.

---

## Image format errors

### Symptom

```
Error: Input buffer contains unsupported image format
   at Sharp.toBuffer (sharp@0.34.5/output.js)
```

This appears in the Hyper3D MAIN_SITE response. It's misleading — it doesn't mean your file is corrupt.

### Three causes (verified)

1. **JPGs with CMYK or unusual colour profiles** — Sharp can't decode them.
2. **Paths containing colons** like `/Users/jackwan/Documents/Claude/Meshy:Blender Agent/` — the upload pipeline sometimes mis-handles the colon.
3. **Hyper3D MAIN_SITE free-trial keys block image-to-3D entirely** — the Sharp error is what you get instead of a clean "feature not available" message. Confirmed 2026-05-02.

### Verified fix

```python
# 1. Re-encode to clean RGB PNG / JPG (strips problematic profiles)
from PIL import Image
import os

clean_dir = "/tmp/clean_<character>"   # ← colon-free path
os.makedirs(clean_dir, exist_ok=True)

pairs = [(orig_front, "front.png"), (orig_back, "back.png"),
         (orig_left, "left.png"), (orig_right, "right.png")]
for src, dst in pairs:
    im = Image.open(src).convert('RGB')
    out = os.path.join(clean_dir, dst)
    im.save(out, 'PNG', optimize=True)

# 2. Verify with `file` command — should show "PNG image data" (not CMYK / EXIF anomalies)
# 3. Confirm size — fal.ai prefers ≥1024 px on the short side
```

If the error persists after re-encoding to clean PNGs in a colon-free path → you're on a **MAIN_SITE free-trial key**. The free trial does not support image-to-3D. Switch to FAL_AI mode with a private key.

---

## Hyper3D / fal.ai mode + key matrix

| Mode | Key type | Image-to-3D | Text-to-3D | What to do |
|---|---|---|---|---|
| MAIN_SITE | private (paid) | ✅ via MCP | ✅ via MCP | `mcp__blender__generate_hyper3d_model_via_images(input_image_paths=[...])` |
| MAIN_SITE | free_trial | ❌ Sharp blocks | ✅ | Tell user to upgrade to a paid key, OR fall back to text-to-3D with a description |
| FAL_AI | private (valid) | ✅ but MCP plugin is broken — bypass via curl | ✅ | See § "FAL_AI curl bypass" below |
| FAL_AI | invalid key | ❌ HTTP 401 | ❌ HTTP 401 | See § "Auth probe" below |

Always run `mcp__blender__get_hyper3d_status` first to know which mode + key type you're on.

---

## Auth probe (cheap pre-flight)

Before burning credit on a real generation, send a tiny POST to fal.ai with a minimal body and check the HTTP code. Saves time when the key in Blender is wrong.

```bash
KEY=$(cat /tmp/.fal_key_<job>)
HTTP=$(curl -s -o /dev/null -w "%{http_code}" \
  -H "Authorization: Key $KEY" \
  -H "Content-Type: application/json" \
  -X POST "https://queue.fal.run/fal-ai/hyper3d/rodin" \
  -d '{}')
case "$HTTP" in
  200|422) echo "Auth OK (key valid)";;   # 200 = job queued empty (cancel it!), 422 = key OK but body invalid
  401)     echo "FAIL: invalid key credentials — ask user to fix in Blender preferences and restart MCP";;
  *)       echo "Unexpected HTTP $HTTP";;
esac
```

⚠️ A 200 response means you accidentally queued a real job — cancel it immediately:
```bash
curl -X PUT "https://queue.fal.run/fal-ai/hyper3d/requests/<request_id>/cancel" -H "Authorization: Key $KEY"
```

Better: probe with a deliberately invalid body (single character `"x"`) so you get 422 instead of 200.

---

## Pulling the FAL key from Blender's running scene (no echo)

The Blender MCP addon stores the key in `bpy.context.scene.blendermcp_hyper3d_api_key`. To use it for direct fal.ai calls without exposing it in the conversation:

```python
# Inside mcp__blender__execute_blender_code
import bpy, os, stat
key = bpy.context.scene.blendermcp_hyper3d_api_key.strip()
path = "/tmp/.fal_key_<job>"
with open(path, "w") as f:
    f.write(key)
os.chmod(path, stat.S_IRUSR | stat.S_IWUSR)   # 0600
print(f"key_len={len(key)}  has_colon={':' in key}  colon_pos={key.find(':')}")
```

A valid fal.ai key is **~69 chars** with a colon at position 36 (`<36-char-id>:<32-char-secret>`). If `has_colon=False` → it's likely a Hyper3D MAIN_SITE token mis-pasted into the FAL_AI field.

---

## FAL_AI curl bypass (working pipeline as of 2026-05)

The Blender MCP plugin's `generate_hyper3d_model_via_images` call is broken in FAL_AI mode (sends null URLs, returns HTTP 422 "Value error, string required" or `'NoneType' is not iterable`). Workaround: drive fal.ai directly.

### Step 1 — Upload images to a public host

fal.ai workers fetch images anonymously. Two options:

**(a) catbox.moe** — quickest, permanent for normal files, no setup:
```bash
for f in front.png back.png left.png right.png; do
  curl -s -F "reqtype=fileupload" -F "fileToUpload=@${f}" https://catbox.moe/user/api.php
done
# Returns: https://files.catbox.moe/xxxxx.png (one per line)
```

**(b) Public GitHub repo** — better for re-runs / asset library:
```
https://raw.githubusercontent.com/<user>/<repo>/main/<character>/<view>.png
```
⚠️ The repo **must be public**. Private repos return HTTP 404 to anonymous fetch (verified — fal.ai workers can't auth with your token).

### Step 2 — POST the generation job

```bash
KEY=$(cat /tmp/.fal_key_<job>)
RESP=$(curl -s -X POST "https://queue.fal.run/fal-ai/hyper3d/rodin" \
  -H "Authorization: Key $KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "input_image_urls": [
      "https://files.catbox.moe/<front>.png",
      "https://files.catbox.moe/<back>.png",
      "https://files.catbox.moe/<left>.png",
      "https://files.catbox.moe/<right>.png"
    ],
    "condition_mode": "concat",
    "bbox_condition": [2, 2, 3],
    "prompt": "Single solid chibi mascot character ... no held items, no horizontal protrusions, single watertight form for fibreglass mall installation",
    "geometry_file_format": "glb",
    "material": "PBR",
    "quality": "medium",
    "tier": "Regular"
  }')
REQ=$(echo "$RESP" | python3 -c "import sys,json; print(json.load(sys.stdin)['request_id'])")
echo "$REQ" > /tmp/.fal_<job>_reqid
```

### Step 3 — Poll status

```bash
curl -s -H "Authorization: Key $KEY" "https://queue.fal.run/fal-ai/hyper3d/requests/${REQ}/status"
# Returns: {"status":"IN_QUEUE"|"IN_PROGRESS"|"COMPLETED"|"FAILED", ...}
```

Exponential backoff: 5 → 8 → 15 → 25 s. Typical inference time: 60–120 s for "Regular" tier.

### Step 4 — Download GLB

```bash
RESULT=$(curl -s -H "Authorization: Key $KEY" "https://queue.fal.run/fal-ai/hyper3d/requests/${REQ}")
GLB_URL=$(echo "$RESULT" | python3 -c "import sys,json; print(json.load(sys.stdin)['model_mesh']['url'])")
curl -s -L "$GLB_URL" -o "$JOB_DIR/raw.glb"
```

### Step 5 — Import into Blender via execute_blender_code

```python
bpy.ops.import_scene.gltf(filepath="<JOB_DIR>/raw.glb")
meshes = [o for o in bpy.context.scene.objects if o.type == 'MESH']
target = max(meshes, key=lambda o: len(o.data.vertices))
target.name = "<character_name>"
```

---

## bbox_condition — must be **integers**

fal.ai/hyper3d/rodin requires `bbox_condition` as a list of three **integers**, not floats. `[1, 1, 1.5]` returns HTTP 422 with `"int_from_float"` error.

Use integer ratios:
- `[2, 2, 3]` for 1:1:1.5 chibi
- `[1, 1, 2]` for 1:1:2 humanoid
- `[2, 1, 2]` for chunky
- `[1, 1, 3]` for tall slim

---

## Storing reference image sets long-term

For repeat runs and brand-asset reuse, push reference image sets to a **public GitHub repo** (e.g. `KaelNebula/tadaland-3d-assets`). Each character gets its own folder:

```
tadaland-3d-assets/
├── README.md
├── apollo/
│   ├── README.md
│   ├── front.png   1254×1254
│   ├── back.png    1254×1254
│   ├── left.png    787×1024
│   └── right.png   807×1024
├── <next-character>/
│   └── ...
```

- Pre-cleaned PNGs (re-encoded from originals) so they pass straight into Rodin without the Sharp error
- Anonymous-fetchable raw URLs that fal.ai can consume directly: `https://raw.githubusercontent.com/<user>/<repo>/main/<character>/<view>.png`
- Audit trail of every set ever fed to the AI

After flipping a private repo to public, the GitHub Varnish CDN may serve stale 404s for ~30 s. Cache-bust by appending `?v=1` to the URL or wait it out.

---

## Common errors when image upload fails

| HTTP / message | Cause | Fix |
|---|---|---|
| `Input buffer contains unsupported image format` | JPG with bad profile, or free-trial key | Re-encode to clean PNG; if persists, switch to paid key |
| `'NoneType' is not iterable` (MCP) | FAL_AI mode MCP plugin bug — null URLs sent | Bypass MCP, use curl directly |
| HTTP 422 `"int_from_float"` | bbox_condition has floats | Use integers only |
| HTTP 422 `Value error, string required` | input_image_urls is null | Use curl with explicit URLs, not the MCP |
| HTTP 401 `invalid key credentials` | Key in Blender field is wrong/expired | Auth probe → ask user to fix in Blender preferences and restart MCP |
| HTTP 403 | Account suspended or out of credit | Check fal.ai dashboard |
| catbox upload returns nothing | Network / file too big | Try GitHub raw URL instead |
