# starflowerH / skills — `3d` 分支

本分支沉淀 **双引擎 3D 建模与制作管线技能集**，后续所有 3D 建模开发统一由以下两个互补技能协同驱动：

## 收录技能

### 1. `sculta`（[skills/sculta/SKILL.md](./skills/sculta/SKILL.md)）— 主力几何与 CAD 建模引擎
- 基于开源项目 [`wrong-nebula/sculta`](https://github.com/wrong-nebula/sculta) v0.4.7（~4.7 MB 原生 Rust / ~0.8 MB WASM）。
- **核心职责**：参数化建模、硬表面/机械零件、建筑道具、布尔/倒角/抽壳/螺纹/放样、Web `.glb`、3D 打印 `.stl`/`.3mf`、工业 CAD `.step`、零 GPU 四视图 `.png` 预览与标尺 `.svg` 工程蓝图。
- **扩展内容**：内置 **§6 Sculta-First → Blender 双引擎交接规范**，确保 `strict: true` 水密流形（`WT=ok, NM=0`）并无缝对接下游制作。

### 2. `blender-skills`（[skills/blender-skills/SKILL.md](./skills/blender-skills/SKILL.md)）— 下游材质、灯光、绑定、动画与雕刻管线
- 精选并重组自开源项目 [`arjun988/blender-skills`](https://github.com/arjun988/blender-skills)（MIT 协议，保留 9 份通用管线参考 + 19 份核心专家手册于 `references/`，按需渐进加载，彻底避免 95 个零散技能造成的提示词上下文膨胀）。
- **核心职责**：PBR 节点材质与 Lookdev、Cycles/EEVEE 灯光与摄影机渲染、骨骼绑定与关键帧动画、有机雕刻与重拓扑、参考图镜头视觉对齐，以及 Unity/Unreal/Godot 游戏引擎导出。
- **双引擎协同**：顶部内置 **Sculta-First 路由原则**——硬表面/参数化几何先由 `sculta` 毫秒级产出水密 `.glb`/`.blend`，再交由 Blender MCP 精修渲染与动画。