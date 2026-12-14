# starflowerH / skills

个人整理维护的 Agent Skills 技能库，按领域划分独立分支管理，方便在不同项目与 AI 编程工具中复用与迭代。

## 分支结构

| 分支 | 定位 | 包含技能 |
| :--- | :--- | :--- |
| `main` | 仓库索引与目录说明 | 根目录 `README.md` |
| `ui` | UI / UX 设计与前端交互技能集 | [`skills/apple-design/SKILL.md`](https://github.com/starflowerH/skills/blob/ui/skills/apple-design/SKILL.md) |

## 使用方式

```bash
# 拉取 UI 技能分支
git clone -b ui https://github.com/starflowerH/skills.git
```

可将 `skills/<skill-name>/` 复制到你的本地技能目录（如 `~/.gemini/config/skills/` 或 `~/.agents/skills/`）即可在会话中自动加载。