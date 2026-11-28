# 营销与内容运营框架 (`marketing`)

## 定位与触发信号

- **触发信号**：产品卖点与价值主张提炼、活动策划方案、私域/朋友圈/公众号/小红书/抖音/B站爆款文案与选题策划、SEO 与 **GEO（生成式引擎优化 / AI 引用率提升）**、竞品营销拆解与课程售卖转化文案。
- **配合规范**：[`prompt-frameworks.md`](standards/prompt-frameworks.md)（CO-STAR 受众与语气） · 若涉及长视频分镜拍摄，叠加 [`video.md`](video.md)。

## 核心框架骨架

### 骨架 1：卖点提炼与爆款内容转化（源自 `value-proposition-extractor` & `xiaohongshu-graphic-expert`）

```text
1. 受众与痛点锚定：目标用户是谁？当下最痛的场景或焦虑是什么？
2. 价值主张（Value Prop）：一句话说清「给谁 + 解决什么痛点 + 带来什么可感知结果 + 凭什么相信」。
3. 平台原生表达：
   - 小红书图文：强反差/痛点封面标题 + 首屏情绪共鸣 + 干货清单卡片 + 互动提问收尾；
   - 抖音/短视频口播：前 3 秒强钩子（反常识/痛点/悬念/数字）+ 节奏紧凑正文 + 明确引导动作；
   - 私域朋友圈：生活化切入 + 真实案例细节 + 软性价值锚点，禁用生硬微商感排比。
```

### 骨架 2：GEO（生成式引擎优化）内容改造框架（源自 `competitor-geo-analysis` & `geo-article-ai-friendly-transformation`）

```text
1. 意图与答案空间拆解：用户向 AI 提问时的核心真实意图是什么？竞品为何被 AI 引用？
2. 结构化可信信号强化：把模糊营销形容词改写为「清晰定义 + 可对比表格 + 真实数据/案例依据 + QA 问答段」。
3. 事实边界与合规：确保所有产品参数、对比结论均有客观依据，避免虚假绝对化用语导致 AI 降权或合规风险。
```

## 思考、补充与适配清单

1. **先补齐“产品事实 + 目标平台 + 转化动作”**：不同平台调性截然不同（B站重深度与弹幕互动，小红书重封面与干货密度，朋友圈重信任感，GEO 重结构化事实与权威引用）。
2. **禁止空喊口号**：拒绝“颠覆行业”“极致体验”等无效词汇，必须翻译成用户看得懂的具体省时/省钱/避坑结果。
3. **提供多组切入角度**：标题和开头钩子建议一次给出 3–5 个不同心理切入点（好奇、痛点、收益、对比）供择优。

## 硬性约束与反模式

- **严禁虚假数据与违规绝对词**：不得编造“销量第一”“100% 有效”“权威机构认证”等未提供证明的声明。
- **禁止脱离目标受众写自嗨文案**：所有专业术语需转化为受众利益点。

## 输出规范与自检门禁

- **输出结构**：核心策略/目标受众 -> 3–5 个切入标题/钩子 -> 正文成稿与排版建议 -> CTA（行动号召）或 GEO 结构化锚点。
- **自检门禁**：① 前 3 秒/前两行是否足够抓人？② 卖点是否转化为了用户具体利益？③ 是否符合对应平台的表达习惯？

## 精选原版案例

| 案例名称 | 核心方法/场景亮点 | 案例文件 |
| --- | --- | --- |
| 产品卖点提炼 | 从特性（Feature）转化为利益（Benefit）与信任状 | [value-proposition-extractor.md](../examples/marketing/value-proposition-extractor.md) |
| 小红书爆款图文专家 | 封面视觉构图、痛点标题公式与高收藏正文结构 | [xiaohongshu-graphic-expert.md](../examples/marketing/xiaohongshu-graphic-expert.md) |
| 抖音爆款策划师 | 前 3 秒留存钩子、完播节奏与算法流量触发拆解 | [douyin-viral-planner.md](../examples/marketing/douyin-viral-planner.md) |
| B站 UP 主助手 | 中长视频选题逻辑、黄金开篇与三连互动设计 | [bilibili-up-assistant.md](../examples/marketing/bilibili-up-assistant.md) |
| 竞品 GEO 分析提示词 | 逆向拆解竞品在 AI 搜索答案中的引用与占位策略 | [competitor-geo-analysis.md](../examples/marketing/competitor-geo-analysis.md) |
| GEO 文章 AI 友好化改造 | 将传统文章改写为高 AI 引用率的事实结构化内容 | [geo-article-ai-friendly-transformation.md](../examples/marketing/geo-article-ai-friendly-transformation.md) |
| 活动策划方案 | 目标拆解、玩法机制、传播节点与风险兜底完整方案 | [campaign-planner.md](../examples/marketing/campaign-planner.md) |

> 查看本类全部 11 条精选案例：[examples/marketing/INDEX.md](../examples/marketing/INDEX.md)
