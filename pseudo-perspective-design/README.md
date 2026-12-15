# 伪透视设计 · Pseudo-Perspective Design

把视觉需求整理成生图提示词、分镜清单或版式说明。可以从零起草，也可以诊断旧稿、只改一处、转换平台语法，或根据参考图规划多视角画面。

它先区分观众要看清什么、哪些事实有依据、哪些地方不能动。电影场景可以强调纵深，白底商品图可以保持均匀光和全清，图表与图标可以只靠平面层级。

## 安装

1. 如果拿到的是压缩包，先解压。找到直接包含 [SKILL.md](./SKILL.md) 和 `references/` 的 `pseudo-perspective-design/` 文件夹，连同参考文件一起复制。不要复制仓库外层目录。
2. 按客户端支持的路径放置。使用项目级 Agent Skills 目录时，入口为 `.agents/skills/pseudo-perspective-design/SKILL.md`。若支持用户级目录，可放在 `~/.agents/skills/pseudo-perspective-design/`。使用 Claude Code 的项目级技能目录时，可放在 `.claude/skills/pseudo-perspective-design/`。
3. 按客户端要求重新加载并确认技能列表中出现该名称。可直接点名 `pseudo-perspective-design` 调用。自动匹配取决于客户端。

## 可以这样问

- **电影构图**　“给我写一段雨后长廊的英文提示词，灯光引向尽头，保持方形，不出现人物。”
- **商品与广告**　“按参考做两张图的 GPT Image 2 提示词。第一张纯白底，整件清晰。第二张突出玻璃质感，左侧留三分之一给后期标题。”
- **局部修改**　“只把这段提示词的背景从灰色改成米色，保留其他内容，只回改后的提示词。”
- **多视图**　“按我给的产品照片规划正面、侧面、手持三镜。哪些信息还需要补拍，请分开写。”
- **平面与信息**　“按附表设计一张横版中文对比图，保留数据和单位，只要版式说明。”

支持按要求整理 GPT Image 2、Nano Banana、Midjourney、FLUX、Stable Diffusion 和即梦等工具的提示词。没有指定平台时优先写自然语言。实际参数、出图与成品校验取决于所用工具和资料。

## 随附手册

| 手册 | 查什么 |
| --- | --- |
| [空间词库与公式](./references/lexicon-and-formulas.md) | 方向、空气、尺度、镜头和光影 |
| [商业与电商](./references/commercial-and-ecommerce.md) | 主图、详情、布光、留白及精华和保健品示例 |
| [多角度与比例](./references/multi-angle-and-scale-lock.md) | 跨视角保持身份、区分未知结构、选用罐装六镜 |
| [平面与信息设计](./references/flat-and-information-design.md) | 图标、流程、服务与课程主视觉、中文图表 |
| [诊断与改写](./references/diagnostics-and-rewrites.md) | 定位问题、控制修改范围、比较改写前后 |

单张照片不足以确定不可见结构或无标尺的真实尺寸。准确标签需要原稿，准确图表需要原始数据。提示词不能代替实物核对、文字校对或 CAD 建模。
