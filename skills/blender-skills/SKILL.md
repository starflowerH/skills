---
name: blender-skills
description: Curated AAA Blender 3D production pipeline (adapted from arjun988/blender-skills, MIT) integrated with Sculta-First dual-engine modeling. Use for Blender MCP workflows including lookdev, PBR shader nodes, Cycles/EEVEE lighting and rendering, rigging, keyframe animation, organic sculpting, retopology, UVs, geometry nodes, reference-image visual matching, QA checklists, and game-engine export (Unity/Unreal/Godot). For pure parametric, mechanical, hard-surface, CAD, or watertight mesh geometry creation, route Stage 1 to the companion `sculta` skill first, then hand off `.glb`/`.blend` here for downstream production.
license: MIT
metadata:
  upstream: https://github.com/arjun988/blender-skills
  companion_skill: sculta
  domain: 3d-modeling
---

# Blender Production Pipeline (`blender-skills` × Sculta Dual-Engine)

Senior Technical Art Director skill pack consolidated from [`arjun988/blender-skills`](https://github.com/arjun988/blender-skills) (MIT) into a single progressive-disclosure skill — zero 95-skill prompt bloat, full AAA pipeline depth on demand, and native **Sculta-First** collaboration.

---

## 1. Dual-Engine Routing Rule (Sculta-First → Blender Downstream)

Always split 3D tasks across the two companion modeling skills (`sculta` + `blender-skills`):

| Task Type | Primary Engine | Why |
| :--- | :--- | :--- |
| Parametric/hard-surface geometry, enclosures, brackets, gears, architectural blockouts, booleans, bevels, shells, threads, `.step`/`.3mf`/`.stl`/`.glb`/`.svg` blueprints | **`sculta` skill (`sculta` MCP)** | ~15 ms cold start, guaranteed watertight manifold (`WT=ok, NM=0`), zero vertex-index hallucination, 3.5× fewer tokens. |
| PBR shader nodes & lookdev, Cycles/EEVEE studio & cinematic lighting, camera & rendering, rigging/armatures, animation, organic sculpting, retopology, reference-photo visual matching, Unity/Unreal/Godot export, editing an open Blender scene | **`blender-skills` (`blender` MCP)** | Full Blender Cycles/EEVEE shader graph, rigging, sculpting, animation, and interactive viewport `look` loop. |

### Standard Sculta → Blender Handoff
1. Build watertight multi-part geometry in **`sculta`** (`strict: true`, `inspect({ lint: true })`, distinct material names per part).
2. Export via `sculta` `export({ paths: ["asset.glb"], scene: true })` (or `.blend` via Blender bridge).
3. Import into Blender via `blender` MCP (`bpy.ops.import_scene.gltf(filepath=...)`), normalize scale/transforms if needed, and run the downstream production pipeline below.

---

## 2. Core Director Workflow (MCP-First)

```
1. ANALYZE   → Identify asset purpose (Hero/Standard/Env), target (Web/Game/Render), and whether Stage 1 geometry belongs in Sculta
2. PLAN      → Define polycount & texture budget (`references/polycount-budgets.md`) and naming (`references/naming-conventions.md`)
3. STAGE 1   → Build precision/hard-surface base geometry in `sculta`, or blockout/sculpt directly in Blender for organic forms
4. STAGE 2   → Execute Materials / UVs / Lighting / Rigging / Animation via `blender` MCP (`references/mcp-integration.md`)
5. INSPECT   → Capture viewport angles with `look` and validate visually (`references/validation-checklist.md`)
6. DELIVER   → Clean transforms, verify normals/UVs, export target format (`references/specialists/export-pipeline.md`)
```

### Mandatory Blender MCP Safety Rules
- Always start with `get_addon_status` and `get_scene_info` before mutating a live Blender scene.
- Look up shader nodes by `node.type` (e.g., `n.type == "BSDF_PRINCIPLED"`), never localized display names.
- Never hardcode Blender enum strings that vary across versions (e.g., `scene.render.engine` / `file_format`); inspect `bl_rna` dynamically.
- Always organize objects into clean collections (`COL_Project` → `COL_Reference`, `COL_Geo`, `COL_Collision`, `COL_Rig`, `COL_Lights`).

---

## 3. On-Demand Reference Library (Progressive Disclosure)

Load **only** the specific reference file(s) needed for the current task:

### Universal Pipeline & Checklists (`references/`)
- [asset-pipeline.md](./references/asset-pipeline.md) — End-to-end production stages and stage gates
- [mcp-integration.md](./references/mcp-integration.md) & [mcp-tools.md](./references/mcp-tools.md) — Driving Blender cleanly through MCP Python calls
- [naming-conventions.md](./references/naming-conventions.md) — Collections, meshes, materials, rigs, bones naming standard
- [polycount-budgets.md](./references/polycount-budgets.md) — Triangle & texture budgets by platform (Mobile/Web/PC/Hero)
- [reference-image-match.md](./references/reference-image-match.md) & [reference-analysis-template.md](./references/reference-analysis-template.md) — Photo/concept-art matching loop (camera first → geometry tiers → lookdev → screenshot diff)
- [validation-checklist.md](./references/validation-checklist.md) & [visual-match-checklist.md](./references/visual-match-checklist.md) — Pre-export QA & visual fidelity verification

### Curated Specialist Playbooks (`references/specialists/`)
| Domain | Specialist File | Key Focus |
| :--- | :--- | :--- |
| **Orchestration** | [blender-director.md](./references/specialists/blender-director.md) | Multi-discipline routing, production briefs, reference matching |
| **Lookdev & Shading** | [materials.md](./references/specialists/materials.md), [lookdev.md](./references/specialists/lookdev.md), [texture-workflow.md](./references/specialists/texture-workflow.md) | PBR Principled BSDF recipes, procedural shaders, baking, ORM packing |
| **Lighting & Render** | [lighting.md](./references/specialists/lighting.md), [rendering.md](./references/specialists/rendering.md), [archviz.md](./references/specialists/archviz.md) | 3-point & cinematic light rigs, Cycles/EEVEE passes, archviz cameras |
| **Rigging & Animation** | [rigging.md](./references/specialists/rigging.md), [animation.md](./references/specialists/animation.md) | Humanoid/mechanical armatures, constraints, walk/combat cycles |
| **Organic & Topology** | [sculpting.md](./references/specialists/sculpting.md), [retopology.md](./references/specialists/retopology.md), [uv-workflow.md](./references/specialists/uv-workflow.md) | Brush passes, clean quad loops, texel density, trim sheets |
| **Blender Geometry & Nodes** | [blender-modeler.md](./references/specialists/blender-modeler.md), [hard-surface.md](./references/specialists/hard-surface.md), [geometry-nodes.md](./references/specialists/geometry-nodes.md), [procedural-modeling.md](./references/specialists/procedural-modeling.md) | Non-destructive modifier stack, scatter/procedural systems (use after Sculta for Blender-native assembly) |
| **Optimization & Export** | [asset-optimization.md](./references/specialists/asset-optimization.md), [export-pipeline.md](./references/specialists/export-pipeline.md), [qa-review.md](./references/specialists/qa-review.md) | LODs, collision proxies, glTF/FBX/USD/Unity/Unreal/Godot export, QA verdict |

---

## Attribution

Core Blender technical-art references and specialist playbooks are curated and adapted from [`arjun988/blender-skills`](https://github.com/arjun988/blender-skills) under the MIT License (see [LICENSE-MIT.txt](./LICENSE-MIT.txt)).
