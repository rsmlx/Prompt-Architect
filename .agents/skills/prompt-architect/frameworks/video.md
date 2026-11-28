# 视频与分镜脚本框架 (`video`)

## 定位与触发信号

- **触发信号**：AI 视频生成提示词（Sora / Veo / Runway / Kling）、多镜头分镜脚本（Storyboard）、产品动画/图生视频（Image-to-Video）工作流、口播短视频/黄金 3 秒钩子剧本，以及长视频章节拆解。
- **配合规范**：若涉及图生视频的首帧锚图设计，先叠加 [`image.md`](image.md)；若涉及账号运营与转化，叠加 [`marketing.md`](marketing.md)。

## 核心框架骨架

### 骨架 1：时间轴连续性分镜框架（源自 `shot-sequence` & `pc-acropolis-15-shot`）

```text
全局锚定（Global Continuity）：
- 视觉锚点（Visual Anchor）：贯穿全片不变的主角外貌、服装/核心道具、光线色调与环境基准；
- 规格与声场：总时长（如 15s）、画幅（16:9 / 9:16）、对白/旁白/环境音/配乐节奏或静音要求。

有序镜头时间轴（严格求和等于总时长）：
- Shot 1 [0s–Xs]：景别（特写/中景/全景）+ 主体核心动作 + 运镜方式（推/拉/摇/移/跟拍/固定）+ 声音线索 -> 转场衔接方式（硬切/匹配剪辑/推进过渡）
- Shot 2 [Xs–Ys]：...
```

### 骨架 2：图生视频（I2V）与短视频口播脚本骨架（源自 `pc-exploded-view` & `spoken-viral-script`）

```text
- 图生视频两步法：Step 1 锁定静态锚点首帧（构图/材质/光影） -> Step 2 只描述首帧之上随时间发生的物理运动、光影演变与镜头推拉，禁止突然切换不相关场景。
- 口播/短片脚本：3 秒黄金钩子（痛点/反常识/悬念） -> 核心信息与演示节奏 -> 情绪高点或反转 -> 明确收口/互动引导。
```

## 思考、补充与适配清单

1. **先检查“时长 vs 动作密度”是否匹配**：15 秒内硬塞 6 个复杂转场和长段对白一定崩坏；强智能体应主动收敛每镜头的动作复杂度，保证物理动作自然可读。
2. **明确素材前提**：区分“纯文生视频”“基于给定首帧图生视频”还是“剪辑已有素材片段”（剪辑任务必须先明确手头有哪些素材、要突出什么故事线）。
3. **跨镜头防漂移**：在多镜头分镜中，关键角色的服装、材质、时代感与光照方向必须在每个 Shot 中被隐式或显式锚定。

## 硬性约束与反模式

- **严禁各镜头秒数相加不等于总时长**：必须验算 `[start–end]` 区间连续无断档且总和吻合。
- **禁止空写“运镜很炫酷”**：写明具体机位运动（如 `slow dolly-in`、`low-angle tracking shot`、`1-second hard cut`）。

## 输出规范与自检门禁

- **输出结构**：全局视觉锚点与规格设定 -> 逐秒/逐镜时间轴分镜表或口播剧本 -> 音频/剪辑衔接备注。
- **自检门禁**：① 所有镜头时长总和是否严格等于目标总时长？② 主体视觉锚点跨镜头是否一致？③ 动作与时长是否匹配不超载？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 分镜脚本与视频生成提示词 | 视觉锚点、有序时间轴与转场/音效规范 | [shot-sequence.md](../examples/video/shot-sequence.md) |
| 6 格分镜控制规范 | 精准控制动漫/叙事风格多格连贯分镜构图 | [pc-6-panel-storyboard-mastery.md](../examples/video/pc-6-panel-storyboard-mastery.md) |
| 15 秒历史纪录片多镜头快切 | 高密度 1 秒硬切多镜头写实历史短片提示词 | [pc-acropolis-at-golden-sunrise-15-shot-his.md](../examples/video/pc-acropolis-at-golden-sunrise-15-shot-his.md) |
| 产品爆炸图动画 (I2V 工作流) | 从静态海报首帧到冲击推镜分层拆解的图生视频链路 | [pc-exploded-view-product-assembly-animation.md](../examples/video/pc-exploded-view-product-assembly-animation.md) |
| 口播爆款文案大师 | 口播节奏、听觉钩子与防书面语僵硬规范 | [spoken-viral-script.md](../examples/video/spoken-viral-script.md) |
| 视频章节拆解 | 将长视频转录文本自动提炼为带时间戳的章节导航 | [fabric-create-video-chapters.md](../examples/video/fabric-create-video-chapters.md) |

> 查看本类全部 9 条精选案例：[examples/video/INDEX.md](../examples/video/INDEX.md)
