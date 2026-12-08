# WordPal 文档

设计阶段的产品文档与设计沿革记录。**运行时行为以根目录 `SKILL.md` 和 `references/` 为准**，本目录只回答"当初为什么这么设计"。

## 目录

| 路径 | 内容 | 版本管理 |
|------|------|---------|
| `PRD_WordPal产品需求文档.md` | 产品需求文档 v1.3：市场分析、目标用户 Persona、用户旅程地图、功能需求（MoSCoW）、技术架构、获客与增长、关键设计决策、开发计划 | 已纳入 git |
| `interview/` | 面试问答手册 7 份：D1 竞品分析、D2 用户研究、D3 可行性评估、D4 需求优先级、S1 用户旅程地图、S2 对话交互设计、S3 UX Writing | 本地保留，已被 `.gitignore` 排除 |

## 注意事项

- **PRD 是设计阶段的快照，不是当前实现的说明书。** 它停留在"Skill + Markdown 词库"方案（`vocab-database.md`、4 字段词条、`review.md` 纯复习流程），而实现已经演进到 SQLite（`vocab.db`）、FSRS 调度、8 级状态系统与 17 种题型。两者冲突时以代码为准。
- **目录结构也有偏差。** PRD 6.1 画的是 `~/.openclaw/skills/wordpal/` 的多技能布局，当前仓库是根目录单技能布局（`package.json`、`SKILL.md` 与 `scripts/` 同级）。
- `interview/` 属于个人面试准备材料，不随 ClawHub 技能包分发，也不会出现在公开仓库中。
