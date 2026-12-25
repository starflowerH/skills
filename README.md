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

## 维护约定

- **一个领域一个分支**：`main` 只放索引（本文件），技能本体放在对应领域分支（如 `ui`、`3d`），不要把技能文件直接提交到 `main`。
- **技能目录结构**：每个技能一个目录 `skills/<skill-name>/`，入口固定为 `SKILL.md`，且文件头带 `name` / `description` frontmatter；长参考资料拆到同目录的 `references/` 下，用相对路径引用，避免写死本机绝对路径。
- **新增技能时同步索引**：在上表补一行（分支、领域、技能链接），并确认「快速拉取」里的克隆命令与分支名一致；新开领域分支时同样补上对应的 `git clone -b <branch>` 示例。
- **提交前自检**：确认 `SKILL.md` 的 frontmatter 能被目标工具解析、文中引用的相对路径在该分支上真实存在、索引表里的 GitHub 链接指向正确的分支与路径。
