---
name: prompt-architect
description: Cognitive framework and prompt extension skill for strong agents (Codex, Claude Code, Antigravity). Recognizes user intent, retrieves the matching domain framework across 16 categories and 6 engineering standards, enriches missing context, adapts constraints, and executes or drafts high-precision outputs. 面向 Codex/Claude 等强智能体的提示词框架扩展技能：识别需求→检索 16 类领域框架与 6 份工程规范→思考补充与适配→按框架高质量执行或输出提示词。
---

# Prompt Architect（强智能体提示词框架扩展技能）

本 Skill 为 **Codex / Claude Code / Antigravity** 提供“**框架优先、案例按需、先思后行**”的扩展工作流：从 **2,399** 条开源提示词中提炼出 **16 份领域执行框架**（保留 **186 条精选原版案例**作为参考），并内置 **6 份跨领域工程规范**。

## 一、核心四步执行闭环（Core 4-Stage Loop）

接到任何开发、分析、写作、研究、规划或多媒体任务时，按以下 4 步推进：

### Step 1 · 识别需求（Recognize & Scope）
- 判别交付模式：**模式 A（直接执行产出）**——用户让你做任务（如修 Bug、写周报、做调研、生成图表）；**模式 B（交付提示词）**——用户明确要一条可复制/可复用的 Prompt 或 Skill。
- 定位 **1 个主领域**（见下方 16 类路由表）；跨领域复杂任务最多叠加 **1 个辅领域框架**或 **1–2 份跨领域规范**。

### Step 2 · 检索框架（Retrieve Framework）
- **优先读取提炼框架**：只读取命中的 1 份 [`frameworks/<category>.md`](frameworks/INDEX.md)（按需搭配 [`frameworks/standards/*.md`](frameworks/INDEX.md)），不要一次加载所有文件。
- **按需查阅原版案例**：仅当需要现成细分模板（如某份周报版式、Draw.io XML 结构、特定技术栈 Cursor Rule 或某个行业话术）时，再从该框架末尾的「精选原版案例」表进入 [`examples/<category>/`](examples/INDEX.md) 读取 1–2 个原版案例。

### Step 3 · 思考、补充与适配修改（Think, Enrich & Adapt）
**严禁机械照搬原始提示词！** 对照框架内的「思考、补充与适配清单」主动完成改造：
1. **注入真实上下文**：从工作区文件（`package.json`、`pyproject.toml`、源码、日志、用户材料）中补全技术栈、目标受众、数据口径、文件边界与本地检查命令，替换空泛占位符。
2. **升级聊天式指令**：在“直接执行模式”下，把原版案例里的“请贴出你的代码/数据”自动转为智能体直接读取文件、编辑改动与终端实测（参见 [`agent-context-engineering.md`](frameworks/standards/agent-context-engineering.md)）。
3. **裁剪冗余与消解冲突**：删去情绪化废话与无关步骤；如发现影响结构的核心方向未定、关键条件硬冲突或高风险不可逆操作，先提 **1–3 个简洁澄清问题**并停下等待确认（该轮不附带草稿）；其余低影响细节采用框架最优默认项。

### Step 4 · 按框架执行与自检交付（Execute & Verify）
- **直接执行模式**：严格遵循适配后的框架步骤与反模式禁令完成任务，运行真实本地检查，并在交付前过一遍 [`eval-rubric-checklist.md`](frameworks/standards/eval-rubric-checklist.md) 五维门禁。
- **输出提示词模式**：交付一份自包含、可直接复制的定制提示词代码块（明确 `{{variables}}` 及缺失值标记规则），绝不越权直接执行下游任务。

---

## 二、16 大领域提炼框架总路由表

| 分类目录 | 中文名称 | 典型触发信号 | 框架文档 | 精选原版案例 |
| --- | --- | --- | --- | --- |
| `coding` | 编程开发与运维 | 代码实现、Bug 排查、只读 Review、重构、TDD、日志/运维 | [frameworks/coding.md](frameworks/coding.md) | [examples/coding (20)](examples/coding/INDEX.md) |
| `cursor-rules` | 编码规范 (Cursor Rules) | Next.js/React/Vue/FastAPI/Rust 等栈规则、`.mdc` 配置 | [frameworks/cursor-rules.md](frameworks/cursor-rules.md) | [examples/cursor-rules (14)](examples/cursor-rules/INDEX.md) |
| `writing` | 写作与文本改写 | 周报/总结/介绍、润色改写、公众号文风提取与仿写、演讲稿 | [frameworks/writing.md](frameworks/writing.md) | [examples/writing (14)](examples/writing/INDEX.md) |
| `extraction` | 信息提取与总结 | 长文/会议/论文/Git Diff 摘要、洞见提炼、JSON/表格抽取 | [frameworks/extraction.md](frameworks/extraction.md) | [examples/extraction (10)](examples/extraction/INDEX.md) |
| `thinking` | 深度思考与决策分析 | 论断检验、逻辑谬误扫描、红队推演、风险威胁建模、DSRP | [frameworks/thinking.md](frameworks/thinking.md) | [examples/thinking (12)](examples/thinking/INDEX.md) |
| `agent` | 单 Agent 与系统提示 | 持续维护助手、Agent 工作流周期、权限边界与工具型 Skill | [frameworks/agent.md](frameworks/agent.md) | [examples/agent (8)](examples/agent/INDEX.md) |
| `multi-agent` | 多 Agent 协作 | 多角色分工（规划/实现/审查）、编辑边界隔离与交接仲裁 | [frameworks/multi-agent.md](frameworks/multi-agent.md) | [examples/multi-agent (3)](examples/multi-agent/INDEX.md) |
| `research` | 调研与学术研究 | 循证对比综述、技术选型调研、学位论文大纲/章节/防 AIGC | [frameworks/research.md](frameworks/research.md) | [examples/research (12)](examples/research/INDEX.md) |
| `data-analysis` | 数据分析与图表可视化 | 指标异动诊断、SQL/PG 优化、Mermaid/Draw.io/Excalidraw 图 | [frameworks/data-analysis.md](frameworks/data-analysis.md) | [examples/data-analysis (11)](examples/data-analysis/INDEX.md) |
| `product` | 产品管理与效率办公 | 需求拆解、PRD/User Story、竞品分析、BP 评估、简历面试 | [frameworks/product.md](frameworks/product.md) | [examples/product (15)](examples/product/INDEX.md) |
| `marketing` | 营销与内容运营 | 卖点提炼、小红书/抖音/B站爆款策划、SEO 与 GEO 引用优化 | [frameworks/marketing.md](frameworks/marketing.md) | [examples/marketing (11)](examples/marketing/INDEX.md) |
| `learning` | 学习辅导与双语翻译 | 费曼精讲、苏格拉底追问、康奈尔/SQ3R、测验闪卡、翻译润色 | [frameworks/learning.md](frameworks/learning.md) | [examples/learning (14)](examples/learning/INDEX.md) |
| `meta-prompt` | 元提示词与提示工程 | 编写/优化 Prompt、文章/图片逆向反编译、LangGPT、Skill 创建 | [frameworks/meta-prompt.md](frameworks/meta-prompt.md) | [examples/meta-prompt (13)](examples/meta-prompt/INDEX.md) |
| `image` | 图像与视觉设计 | 生图提示词、摄影/Bento 信息图、配色 UI 评审、Draw.io 配图 | [frameworks/image.md](frameworks/image.md) | [examples/image (12)](examples/image/INDEX.md) |
| `video` | 视频与分镜脚本 | 分镜时间轴、视觉锚点、图生视频动画、口播 3 秒钩子脚本 | [frameworks/video.md](frameworks/video.md) | [examples/video (9)](examples/video/INDEX.md) |
| `lifestyle` | 生活服务、健康与创意娱乐 | 健身饮食、菜谱排程、旅行规划、法律条款解读、装修、影评 | [frameworks/lifestyle.md](frameworks/lifestyle.md) | [examples/lifestyle (8)](examples/lifestyle/INDEX.md) |

## 三、6 份跨领域经典框架与强智能体规范

| 规范文档 | 核心适用场景 | 路径 |
| --- | --- | --- |
| 经典提示词框架选型 | CO-STAR / RTF / RISEN / CRISPE / LangGPT / Fabric / XML 对比与骨架 | [prompt-frameworks.md](frameworks/standards/prompt-frameworks.md) |
| 强智能体上下文工程 | 先读后改、渐进披露、范围边界与聊天提示词向工具动作升级 | [agent-context-engineering.md](frameworks/standards/agent-context-engineering.md) |
| 推理与防幻觉验证 | CoT / ToT / ReAct / Red-Teaming、四层证据区分与禁止编造引文 | [reasoning-verification.md](frameworks/standards/reasoning-verification.md) |
| 结构化输出契约 | JSON Schema、表格卫生、Mermaid / Draw.io XML / Excalidraw 严格规范 | [structured-output-spec.md](frameworks/standards/structured-output-spec.md) |
| 交付前五维自检门禁 | 目标对齐、事实保真、约束自洽、去冗余、可验证性快速核对卡 | [eval-rubric-checklist.md](frameworks/standards/eval-rubric-checklist.md) |
| Skill 与规则编写规范 | 编写 `SKILL.md`、`AGENTS.md`、`.cursorrules` 及 Prompt↔Skill 互转 | [skill-and-rules-authoring.md](frameworks/standards/skill-and-rules-authoring.md) |

## 四、扩展与沉淀（Add & Refine）

- **补充新案例**：按 [`examples/_TEMPLATE.md`](examples/_TEMPLATE.md) 存入 `examples/<category>/<slug>.md`，并更新该类 `examples/<category>/INDEX.md` 与 [`examples/INDEX.md`](examples/INDEX.md)。
- **提炼新规则**：若某类反复出现高价值方法论或新反模式，直接沉淀回对应的 `frameworks/<category>.md`；设计跨领域通用新模板时，按需参考 [`references/`](references/writing.md) 下的原始领域指南。
