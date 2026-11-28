# 图像与视觉设计框架 (`image`)

## 定位与触发信号

- **触发信号**：生成 AI 绘画/摄影/海报/产品主图/Bento 信息图/头像 IP 提示词、将中文想法翻译润色为高精度英文生图词、设计配色方案与 UI 视觉评审、或用 Draw.io XML 绘制文章插图/封面/知识长图。
- **配合规范**：[`structured-output-spec.md`](standards/structured-output-spec.md)（若输出 Draw.io/SVG/JSON 视觉参数）

## 核心框架骨架

### 骨架 1：六要素自然语言生图公式（源自 `visual-brief` & `art-prompt-translator`）

```text
1. Purpose & Format：明确视觉用途（封面/电商主图/信息图/头像）与画幅比例（16:9 / 3:4 / 1:1）。
2. Subject & Action：核心主体、外观细节、材质质感、动作姿态与表情。
3. Setting & Composition：所处环境、景别机位（特写/俯拍/低角度）、视觉焦点与留白区域（如上方留 1/3 放标题）。
4. Lighting & Color：光源方向与质感（柔光/黄金时刻/霓虹轮廓光）+ 主辅配色方案。
5. Style & Medium：摄影机/胶片质感（35mm/微距/棚拍）或艺术媒介（粘土定格/版画/极简矢量/3D玻璃拟态）。
6. Reference Anchors（如有参考图）：显式区分「必须保留的特征」与「允许改变的元素」。
```

### 骨架 2：信息图 / 商业卡片 / Draw.io 配图专项骨架（源自 `nano-banana` & `wechat-article-illustration`）

```text
- 信息图 / Bento Grid：先规划网格分区（如 4/6/8 模块）与各块核心文字槽位，强调清晰排版留白与风格统一。
- 公众号封面 / 文章插图（Draw.io）：生成标准 `<mxfile>` XML，严格控制画布尺寸、配色对比度、图标留白与文字防溢出。
```

## 思考、补充与适配清单

1. **先问清视觉用途与版面限制**：如果是一张毫无用途的空白描述，补充“画幅比例、主体焦点与是否需要留白放标题文字”；若是背景图，必须显式说明留白方位。
2. **语言与模型语法适配**：Midjourney / Flux / Imagen / Nano Banana 对英文自然语言描述和摄影术语响应最稳；除非用户明确指定平台（如 `--ar 16:9` 或独立 Negative Prompt 框），否则不要盲目拼接特定平台私有后缀，改用自然语言正面描述想避免的杂乱。
3. **文字渲染提示**：凡画面内需出现准确文字（如引语卡片 Quote Card、海报标题），用双引号把精确文本括起来并指定字体风格与位置。

## 硬性约束与反模式

- **禁止堆砌相互冲突的风格词**：如同时要求“极简扁平矢量”与“8K 超写实棚拍皮肤毛孔”。
- **禁止用抽象情绪词替代可见画面**：把“高级感、震撼、赛博”翻译为具体的光影（冷青与琥珀双色轮廓光）、材质（拉丝金属/磨砂玻璃）与景深。

## 输出规范与自检门禁

- **输出结构**：连贯可读的生图提示词代码块（英文优先或按用户要求提供双语对照）+ 关键变量槽位（如文字/主体替换点）+ 构图配色简要说明。
- **自检门禁**：① 风格、材质、机位与光影是否协调一致？② 需要留白或文字的区域是否写清位置？③ 画面元素是否全部具象可检验？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 结构化生图提示词模板 | 用途、主体、构图留白、光影色彩与媒介自然语言骨架 | [visual-brief.md](../examples/image/visual-brief.md) |
| AI 绘画提示词翻译 | 将简单中文画面词扩写为精准 Midjourney/Flux 英文词 | [art-prompt-translator.md](../examples/image/art-prompt-translator.md) |
| Nano Banana 信息图 (Bento Grid) | 8 模块液态玻璃产品信息图与变量槽位写法 | [nano-banana-2-premium-liquid-glass-bento-grid.md](../examples/image/nano-banana-2-premium-liquid-glass-bento-grid.md) |
| Nano Banana 名人引语卡片 | 支持中英文字体定制与 `{argument}` 变量的视觉卡片 | [nano-banana-1-wide-quote-card-with-portrait-an.md](../examples/image/nano-banana-1-wide-quote-card-with-portrait-an.md) |
| 粘土定格头像微距摄影 | 微距光影、材质肌理与肖像主体精准控制 | [nano-banana-1-profile-avatar-stop-motion-c.md](../examples/image/nano-banana-1-profile-avatar-stop-motion-c.md) |
| 宽幅知识插画信息图 | 长图版面结构、信息密度控制与视觉引导规范 | [wide-knowledge-infographic-generator.md](../examples/image/wide-knowledge-infographic-generator.md) |
| 公众号文章插图 Draw.io 生成 | 直接输出可导入编辑的配图 XML 规范 | [wechat-article-illustration-prompt.md](../examples/image/wechat-article-illustration-prompt.md) |

> 查看本类全部 12 条精选案例：[examples/image/INDEX.md](../examples/image/INDEX.md)
