# Pseudo-Perspective Design · 伪透视设计

把“画面太平”“想要巨物压迫感”这类视觉需求转成可直接使用的英文生图提示词。这个技能也能诊断已有提示词，解释机位、尺度、光线和空气层次怎样影响画面。

**[下载原版技能 ZIP](./pseudo-perspective-design-skill.zip?raw=true)** · [查看技能说明](./pseudo-perspective-design/SKILL.md) · [浏览改写案例](./pseudo-perspective-design/references/diagnostics-and-rewrites.md)

## 安装

1. 下载上面的技能 ZIP 并解压，找到 `pseudo-perspective-design/`。如果使用 GitHub 的 **Code → Download ZIP**，先进入解压出的仓库目录，再找到同名技能文件夹。
2. 复制整个技能文件夹，保留其中的 `SKILL.md` 和 `references/`。例如，使用项目级 `.agents/skills/` 的客户端，应能在 `.agents/skills/pseudo-perspective-design/SKILL.md` 找到入口文件。
3. 在客户端确认已加载该技能。其他目录选项见[安装说明](./pseudo-perspective-design/README.md)。自动匹配取决于客户端，也可以点名调用。

## 试一试

> 用 pseudo-perspective-design 改写「雨夜的小巷，两侧都是霓虹灯」。希望街道显得很深，保留方形画幅。

一版可用的提示词如下。

> A rain-soaked alley seen from just above a foreground puddle, neon reflections tracing diagonal lines toward a distant vanishing point, a lone pedestrian in sharp focus halfway down the street, far windows fading into blue mist.

建议画幅为 `1:1`。近处水洼建立尺度参照，反光把视线带向远处，薄雾让远景与人物分开。

## 使用提示

- 仅在目标平台明确支持 Midjourney 对应语法时附加 `--ar` 和 `--s`。平台未知时，请单列画幅，省略这两个参数。
- 画幅、焦距和风格化数值是创作建议。先满足明确的画幅和光线要求，再结合机位与取景调整透视。长焦极简构图可以在主体周围保留大面积留白。
- 本仓库保留原始技能 ZIP，展开的四份 Markdown 与包内文件逐字节一致。原包 SHA-256 为 `7df156699a8c660fff708636303a07d1a14050405b41ac703e07eab338f94cfc`。
