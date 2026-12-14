# starflowerH / skills

个人整理维护的 Agent Skills 技能库，按领域划分独立分支管理，适配 Antigravity、Codex、CodeBuddy 等 AI 编程助手。

## 分支结构

| 分支 | 领域 | 收录技能 |
| :--- | :--- | :--- |
| `main` | 仓库索引与目录说明 | 根目录 `README.md` |
| `ui` | UI / UX 设计与前端交互 | [`skills/apple-design/SKILL.md`](https://github.com/starflowerH/skills/blob/ui/skills/apple-design/SKILL.md) |
| `3d` | 3D 建模双引擎（Sculta + Blender） | [`skills/sculta/SKILL.md`](https://github.com/starflowerH/skills/blob/3d/skills/sculta/SKILL.md)、[`skills/blender-skills/SKILL.md`](https://github.com/starflowerH/skills/blob/3d/skills/blender-skills/SKILL.md) |

## 快速拉取

```bash
# 拉取 UI 设计技能分支
git clone -b ui https://github.com/starflowerH/skills.git

# 拉取 3D 建模双引擎技能分支
git clone -b 3d https://github.com/starflowerH/skills.git
```

将对应分支中的 `skills/<skill-name>/` 复制到目标工具的全局技能目录（`~/.gemini/config/skills/`、`~/.codex/skills/`、`~/.codebuddy/skills/`）即可生效。