# one-end-ppt-skill

**one-end-ppt-skill** 是一个独立的 **Agent Skill**，专注于高质量、原生可编辑的**年终总结、述职汇报与职场复盘 PPT** 制作。

它与底层渲染引擎彻底解耦——推荐与独立的 **[PPTForge MCP](https://github.com/deermiya/PPTForge)** 搭配使用，实现：

- **公司 `.pptx` 模板严格继承**：自动提取母版、占位符、主题色板与中英文字体，不破坏公司 Logo 与规范。
- **先纲后画（Ghost Deck 逻辑自检）**：强制结论型标题（Action Title），把零散周报/月报/Excel 提炼为清晰的述职叙事链。
- **高审美页面角色库 + 设计 Token**：融合瑞士网格、大字报核心 KPI 页、原生 Excel 驱动数据图表与 30%+ 留白规范。
- **结构 + 视觉双校验闭环**：自动检测越界、重叠与文本溢出，并结合单页 PNG 预览逐页微调。

## 安装方式

将本目录直接放入你使用的 AI Agent 的 Skills 目录即可：

- Claude Code / 通用 Agent：`~/.agents/skills/one-end-ppt-skill/` 或 `~/.claude/skills/one-end-ppt-skill/`
- Codex：`$CODEX_HOME/skills/one-end-ppt-skill/`

## 目录结构

```text
one-end-ppt-skill/
├── SKILL.md                        # 6 阶段核心工作流（模式识别 -> Ghost Deck -> 模板锁定 -> 原生构建 -> 双校验 -> 交付）
└── references/
    ├── narrative-playbook.md       # 年终总结 10 页标准叙事弧、Action Title 与去 AI 味规范
    ├── page-roles.md               # 6 大高频页面角色与 PPTForge JSON 版式蓝图
    ├── design-tokens.md            # 模式 A 模板继承规则 + 模式 B 三套内置高级配色 Token
    └── qa-checklist.md             # 结构审计 + 视觉截图双校验清单
```
