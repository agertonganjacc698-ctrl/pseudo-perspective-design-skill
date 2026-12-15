# 伪透视设计 · Pseudo-Perspective Design

把视觉需求整理成生图提示词、分镜清单或版式说明。可以从零起草，也可以诊断旧稿、只改一处、转换平台语法，或根据参考图规划多视角画面。

它先区分观众要看清什么、哪些事实有依据、哪些地方不能动。电影场景可以强调纵深，白底商品图可以保持均匀光和全清，图表与图标可以只靠平面层级。

**[下载技能 ZIP](./pseudo-perspective-design-skill.zip?raw=true)** · [查看项目长图](./docs/project-guide.jpg?raw=true) · [阅读 SKILL.md](./pseudo-perspective-design/SKILL.md)

## 同一款音箱，四张图怎么做？

> 用 pseudo-perspective-design 为这款橙色音箱规划白底主图、提带特写、露营场景和一张 16:9 海报。保留实物颜色，海报左侧 40% 留给后期标题。

| 图片 | 第一眼要看清什么 | 构图安排 |
| --- | --- | --- |
| 上架主图 | 音箱外形与颜色 | 连同提带完整入画，白底、均匀柔光，前后清晰 |
| 详情特写 | 编织网布和提带接合处 | 微距侧光呈现纹理，接缝清晰，无依据的细节先补拍 |
| 使用场景 | 商品放在营地里是什么样 | 让音箱在营桌上清楚可见，帐篷退到背景，正面补光保留橙色 |
| 海报 | 商品与标题的阅读顺序 | 音箱在右，左侧 40% 保持干净，标题另排 |

如果只给了一张正面照，技能会列出能据此规划的镜头和需要补充的资料。准确的背面接口、内部结构和实物尺寸需要相应照片或规格。

## 安装


1. 如果拿到的是压缩包，先解压。找到直接包含 [SKILL.md](./pseudo-perspective-design/SKILL.md) 和 `references/` 的 `pseudo-perspective-design/` 文件夹，连同参考文件一起复制。不要复制仓库外层目录。
2. 按客户端支持的路径放置。使用项目级 Agent Skills 目录时，入口为 `.agents/skills/pseudo-perspective-design/SKILL.md`。若支持用户级目录，可放在 `~/.agents/skills/pseudo-perspective-design/`。使用 Claude Code 的项目级技能目录时，可放在 `.claude/skills/pseudo-perspective-design/`。
3. 按客户端要求重新加载并确认技能列表中出现该名称。可直接点名 `pseudo-perspective-design` 调用。自动匹配取决于客户端。

## 其他用法

- **电影构图**　“给我写一段雨后长廊的英文提示词，灯光引向尽头，保持方形，不出现人物。”
- **商品与广告**　“按参考做两张图的 GPT Image 2 提示词。第一张纯白底，整件清晰。第二张突出玻璃质感，左侧留三分之一给后期标题。”
- **局部修改**　“只把这段提示词的背景从灰色改成米色，保留其他内容，只回改后的提示词。”
- **多视图**　“按我给的产品照片规划正面、侧面、手持三镜。哪些信息还需要补拍，请分开写。”
- **平面与信息**　“按附表设计一张横版中文对比图，保留数据和单位，只要版式说明。”

支持按要求整理 GPT Image 2、Nano Banana、Midjourney、FLUX、Stable Diffusion 和即梦等工具的提示词。没有指定平台时优先写自然语言。实际参数、出图与成品校验取决于所用工具和资料。

## 五份参考手册

| 手册 | 查什么 |
| --- | --- |
| [空间词库与公式](./pseudo-perspective-design/references/lexicon-and-formulas.md) | 方向、空气、尺度、镜头和光影 |
| [商业与电商](./pseudo-perspective-design/references/commercial-and-ecommerce.md) | 主图、详情、布光、留白及精华和保健品示例 |
| [多角度与比例](./pseudo-perspective-design/references/multi-angle-and-scale-lock.md) | 跨视角保持身份、区分未知结构、选用罐装六镜 |
| [平面与信息设计](./pseudo-perspective-design/references/flat-and-information-design.md) | 图标、流程、服务与课程主视觉、中文图表 |
| [诊断与改写](./pseudo-perspective-design/references/diagnostics-and-rewrites.md) | 定位问题、控制修改范围、比较改写前后 |

单张照片不足以确定不可见结构或无标尺的真实尺寸。准确标签需要原稿，准确图表需要原始数据。提示词不能代替实物核对、文字校对或 CAD 建模。

## 一图看懂项目

[打开高清长图](./docs/project-guide.jpg?raw=true) · 图片为 AI 构图示意，图表使用示例数据。技能 ZIP 只包含七份 Markdown 文档。

![伪透视设计指南，涵盖六类使用者、商业与平面设计示例、多角度规划、空间构图与使用方法](./docs/project-guide.jpg)

ZIP 的 SHA-256 校验值为 `634fb10a0e920538738527cd83960f4f4222146cf6036e756df91e2d03f47489`。
