# starflowerH / skills — `ui` 分支

本分支专门沉淀个人打磨与实战验证过的 **UI / UX 设计与交互工程 Agent Skills**。

## 收录技能

### 1. `apple-design`（[skills/apple-design/SKILL.md](./skills/apple-design/SKILL.md)）
基于 Apple WWDC 流体交互设计哲学（*Designing Fluid Interfaces*、*The Details of UI Typography*、*Principles of Great Design*），并结合实战项目重构经验，重点补充了以下核心规范：

- **浅色简约四层材质体系（§12.1）**：L0 暖瓷底板（`#F5F5F7`）→ L1 凹陷分段轨道 → L2 纯白浮起卡片 → L3 液态磨砂浮层（`backdrop-filter: blur(20–24px) saturate(180%)` + 顶部镜面高光边），明确浅色防发白规则与色彩克制比例。
- **苹果毛玻璃模糊透明按键与控件层级（§12.2）**：单主色实心 CTA、半透明磨砂次级按钮（`.apple-glass-btn`）、一体化悬浮磨砂控制胶囊（`.glass-control-capsule`）、凹陷分段控制器、即时按压缩放反馈与精细指针悬停隔离。
- **科学布局与视觉一致性（§12.3）**：居中磨砂分段导航、非对称双栏工作室布局、等宽网格杜绝单行孤立胶囊、地图/画布悬浮面板视口避让偏移、以及离线可靠的浅色生态一致性。
- **完整物理流体交互与无障碍规范（§1–§17）**：弹簧阻尼参数、手势速度继承、动量投影、可打断交互、光学字距、`prefers-reduced-motion` / `prefers-reduced-transparency` / `prefers-contrast` 降级。