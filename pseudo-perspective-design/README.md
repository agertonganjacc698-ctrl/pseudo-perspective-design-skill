# Pseudo-Perspective Design (AI 空间设计意图转译 Skill)

将模糊的视觉/空间设计意图，精准转译为具备强烈纵深感、空气层次、巨物压迫、光学镜头语言与光影雕刻的高质量 AI 生图提示词（适用于 Midjourney、Flux、Stable Diffusion、Nano Banana、即梦等）。

## 目录结构

```text
pseudo-perspective-design/
├── SKILL.md                               # 核心协议：心智模型、意图路由表、执行流程与防冲突体检
├── README.md                              # 安装与使用说明（本文件）
└── references/
    ├── lexicon-and-formulas.md            # 五大维度双语词库、6 套实战公式、机制组合避冲表
    └── diagnostics-and-rewrites.md        # 6 大平面化病灶诊断、画幅/参数规范、前后改造对照案例
```

## 快速安装

将解压后的 `pseudo-perspective-design` 整个文件夹放入对应 AI 工具的 Skills 目录即可：

- **Antigravity / 通用 Agent Skills**
  - 项目级：`<你的项目>/.agents/skills/pseudo-perspective-design/`
  - 全局级：`~/.agents/skills/pseudo-perspective-design/`
- **Claude Code**
  - 项目级：`<你的项目>/.claude/skills/pseudo-perspective-design/`
  - 全局级：`~/.claude/skills/pseudo-perspective-design/`
- **Cursor / Codex / 其他支持 SKILL.md 的客户端**
  - 放入对应工具的 `skills/` 目录即可自动识别。

## 使用示例

安装后，直接用自然语言说出你的视觉意图或痛点即可自动触发：

- **从零写提示词**：`帮我写一个雨夜赛博朋克小巷的提示词，要有强烈的电影纵深感`
- **长焦压缩 / 悬日**：`想画一个孤独的旅人站在巨大落日前，要高级杂志极简感`
- **微缩模型**：`画一个海边港口，要有移轴微缩玩具模型的感觉`
- **旧提示词诊断升级**：`我这个提示词出图太像普通游客照、画面太平了，帮我用伪透视升级一下：A man standing in front of a tall building.`

## 核心能力

1. **设计意图 → 空间策略路由**：自动将情绪/视觉需求映射到线性延伸、空气透视、强制尺度反差、长焦压缩、移轴微缩或光影雕刻。
2. **物理一致性防冲突体检**：出词前自动拦截广角/长焦冲突、`uniform lighting` 破坏立体感、`1:1` 压扁透视、过高 `--s` 装饰化等常见问题。
3. **可解释、可微调**：每次输出均附带「意图 → 关键触发词」映射，方便按单一维度精准迭代，告别盲目抽卡。
