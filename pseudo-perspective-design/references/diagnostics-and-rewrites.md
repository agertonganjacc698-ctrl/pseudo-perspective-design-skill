# 诊断、局部改写与格式转换

供 B 模式按需查阅。遵守[主协议](../SKILL.md)的约束优先级。先区分需要改善的症状与用户故意选择的风格。白底、方图、平光、扁平造型本身都可以是正确答案。

## 先划定修改范围

- **只转格式**。提取主体、数量、位置、原文、否定项、画幅及参考图作用，仅转换目标工具语法，不加场景、道具、镜头或风格。若还指定改一处，先更新该项，保留其他条件。
- **局部修改**。写清允许改动的对象和区域，其余内容沿用原图。只换背景时保留主体的原始投影、位置、标识和光泽，勿因实测高宽比与照片不同而拉伸主体。若要求像素级一致，保留原图层并用蒙版合成，交付前逐像素比较保护区。仅有文字提示时说明无法据此确认一致。
- **诊断与重写**。先看用户希望观众注意什么，再找干扰这一目的的线索。优先做一个能检验的改变，保留原题材与必要物件。要求只给成品时省略过程说明。若只拿到旧提示词，描述可能的成因，不把推测说成看到的图像缺陷。
- **同时做多张**。每张单列用途和限制，只共享已确认的产品事实与指定风格。单张局改不触发整套重拍。跨角度的不可见部件参见[多角度手册](./multi-angle-and-scale-lock.md)。

## 六类常见问题

| 现象 | 先确认 | 可尝试的最小调整 |
|---|---|---|
| 街道像一排贴纸 | 是否希望视线进入远处 | 把两侧路缘或灯带写成汇向同一消失点的线，标出终点 |
| 背景信息抢主体 | 哪些信息必须读清 | 减少无关物件，或让次要区域对比降低。全清图保留边缘清晰度 |
| 巨物像普通合影 | 有没有可信的尺度参照 | 保留易辨认的小人物或门窗，让建筑占据主体面积。真实商品比例图不用夸张透视 |
| 人物或商品融进背景 | 眼神、轮廓、瓶标哪处最重要 | 人像可补眼神光或调整侧光；商品可调背景明度或边缘反差，保留要求的均匀柔光 |
| 构图拥堵、标题压住主体 | 核对主体占比、位置及排版区能否同时成立 | 移走干扰项，按指定方向留净空。条件冲突时列出能调整的选项再确认 |
| 装饰压过信息 | 比较材质、图案与文字的显眼程度 | 减弱多余光斑、纹饰或特效。保持原画幅，只有用户允许调整风格时才试改风格强度 |

商品上架和广告的取舍详见[商业手册](./commercial-and-ecommerce.md)。图表或扁平画面优先检查层级、对齐、阅读顺序、数据和色数，详见[平面与信息设计](./flat-and-information-design.md)。

## 画幅和参数在最后处理

指定的 1:1、3:4 或其他比例优先保留。方形人像可用半身取景突出眼神，白底商品可居中完整展示。用户希望有纵深时才考虑对角线、遮挡、远近明度差等手段。未指定尺寸时按用途推荐画幅。

转换平台前将参数还原为意图。例如 Midjourney 输入：

> A cobalt teapot on linen --ar 4:5 --no lettering petals --s 120

转为 GPT Image 2 的自然语言示例：

> Vertical 4:5 composition. A cobalt teapot on linen. No lettering or petals.

其中 `--ar` 保留画幅，`--no` 后的每个排除项都保留。区分“禁止新增文字”和“移除已有标签”，若与品牌要求冲突，先确认。没有等价项的风格数值、种子或参考权重不可假称精确映射，必要时另列需在工具中设置的条件。仅当目标明确为 Midjourney 且用户需要相应语法时，才在提示词末尾添加适用参数。以下案例不预设平台。

## 四组改写示例

### Case 1 · 街道的视线走向

- 原句：`A street, buildings on both sides, blue sky.`
- 改写：`A street beneath a clear blue sky, the curb lines and rows of buildings converging toward a single distant vanishing point, viewed from just above the pavement.`
- 核对蓝天和两侧建筑仍在，近处路缘能把视线送往远方。

### Case 2 · 森林的远近层次

- 原句：`A forest with many trees, bushes, grass, rocks, mountains in the back.`
- 改写：`Grass and rocks frame the near edge of a forest clearing. Bushes cluster beneath clearly defined pine trunks. Beyond them, successive mountain ridges fade into pale mist.`
- 用三层明度组织原有景物。要求无雾时改用轮廓重叠和远近大小。

### Case 3 · 高楼的尺度反差

- 原句：`A man standing in front of a tall building.`
- 改写：`A tiny silhouette of a man looking up at a gigantic monolithic skyscraper, extreme low angle, worm's-eye view, overwhelming scale, dramatic contrast.`
- 检查人物虽小仍可识别，向上的视线和楼体方向一致。只在用户希望宏大压迫感时采用。

### Case 4 · 走廊人像的眼神

- 原句：`A woman in a coat standing in a hallway, uniform lighting, clear details.`
- 改写：`A waist-up portrait of a woman in a coat standing in a hallway. Even soft light keeps her features and coat details clear. Her eyes are in crisp focus with small catchlights against a quiet, darker wall.`
- 保持均匀光，靠眼神和背景明度突出主体。仅在允许调整取景时改成半身。

以上检查用于审阅方案。只有拿到成图，才能核实可读性、保护区域和真实画幅。
