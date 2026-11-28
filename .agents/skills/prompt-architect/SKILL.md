---
name: prompt-architect
description: Master prompt library skill managing 2,399 categorized reusable prompts across 16 domains. Use whenever the user wants to search, browse, call, adapt, organize, or add prompts in the library, or write/improve an AI prompt or agent instruction. 汇总并管理全库 2,399 条分类提示词，支持高频直达、两级索引检索、套用改写、新增收录与定制编写。
---

# Prompt Architect（总提示词库管理与调用技能）

本 Skill 统一管理仓库内 **2,399 条已分类、去重、核验开源协议的高质量提示词**（覆盖 `16` 个一级大类、`54` 个二级子类；保留英文/中文原版正文，统一配备中文标题、适用场景与双语检索标签）。

## 一、高频王牌提示词直达表（Quick-Call Top Picks）

命中以下高频场景时，**跳过翻找目录，直接读取对应文件**并在替换变量后交付或执行：

| 场景关键词 | 提示词名称 | 直达文件 | 语言 |
| --- | --- | --- | --- |
| 代码审查 / PR Review | 代码审查（按风险分级） | [coding/code-review.md](prompts/coding/code-review.md) | `zh` |
| 全栈深度 Code Review | Code Review Excellence | [coding/code-review-excellence-prompt.md](prompts/coding/code-review-excellence-prompt.md) | `zh` |
| Bug 排查与修复 | Bug 修复 | [coding/dev-bug-fix-prompt.md](prompts/coding/dev-bug-fix-prompt.md) | `zh` |
| 功能实现 / Vibe Coding | 代码实现 | [coding/dev-implementation-prompt.md](prompts/coding/dev-implementation-prompt.md) | `zh` |
| 陌生仓库探索与 ADR | Claude Code 架构探索与 ADR | [coding/claude-code-discover-architecture-decision-recor.md](prompts/coding/claude-code-discover-architecture-decision-recor.md) | `en` |
| TDD 测试驱动开发 | Claude Code TDD 工作流 | [coding/claude-code-test-driven-development-workflow.md](prompts/coding/claude-code-test-driven-development-workflow.md) | `en` |
| Next.js / TypeScript 规范 | Next.js TypeScript Cursor Rules | [cursor-rules/nextjs-typescript-cursorrules-prompt-file.md](prompts/cursor-rules/nextjs-typescript-cursorrules-prompt-file.md) | `en` |
| Python FastAPI 规范 | Python FastAPI Cursor Rules | [cursor-rules/python-fastapi-best-practices-cursorrules-prompt.md](prompts/cursor-rules/python-fastapi-best-practices-cursorrules-prompt.md) | `en` |
| 文本润色与结构改写 | 文本润色与结构改写 | [writing/rewrite-and-polish.md](prompts/writing/rewrite-and-polish.md) | `zh` |
| 周报 / 工作复盘 | 周报撰写 | [writing/doc-weekly-report-prompt.md](prompts/writing/doc-weekly-report-prompt.md) | `zh` |
| 英文文章润色 | 优化写作 (Improve Writing) | [writing/fabric-improve-writing.md](prompts/writing/fabric-improve-writing.md) | `en` |
| 提取核心洞见 / 长文精华 | 提取核心洞见 (Extract Wisdom) | [extraction/fabric-extract-wisdom.md](prompts/extraction/fabric-extract-wisdom.md) | `en` |
| 长文档结构化信息抽取 | Gemini 结构化上下文抽取 | [extraction/google-gemini-structured-context-extraction.md](prompts/extraction/google-gemini-structured-context-extraction.md) | `en` |
| 论点逻辑与谬误分析 | 分析论断 (Analyze Claims) | [thinking/fabric-analyze-claims.md](prompts/thinking/fabric-analyze-claims.md) | `en` |
| 红队思维与反脆弱推演 | 红队思维推演 (Red Team) | [thinking/fabric-t-red-team-thinking.md](prompts/thinking/fabric-t-red-team-thinking.md) | `en` |
| 仓库持续维护助手 | 仓库持续维护 Agent | [agent/repo-maintenance-agent.md](prompts/agent/repo-maintenance-agent.md) | `zh` |
| 多角色分工与交接 | 规划-实现-审查多角色协作 | [multi-agent/plan-implement-review.md](prompts/multi-agent/plan-implement-review.md) | `zh` |
| 多源调研与证据综述 | 多源资料调研与对比综述 | [research/evidence-synthesis.md](prompts/research/evidence-synthesis.md) | `zh` |
| 学位论文大纲与撰写 | 论文写作：大纲审核 · 理工科 | [research/paper-write-prompt-1.md](prompts/research/paper-write-prompt-1.md) | `zh` |
| 指标计算与异常诊断 | 数据指标计算与异常诊断 | [data-analysis/metric-diagnostic.md](prompts/data-analysis/metric-diagnostic.md) | `zh` |
| Mermaid / Draw.io 图表 | 生成 Mermaid 图表 | [data-analysis/fabric-create-mermaid-visualization.md](prompts/data-analysis/fabric-create-mermaid-visualization.md) | `en` |
| 需求分析与 PRD 文档 | 生成 PRD (Create PRD) | [product/fabric-create-prd.md](prompts/product/fabric-create-prd.md) | `en` |
| 小红书爆款图文 | 小红书爆款图文专家 | [marketing/xiaohongshu-graphic-expert.md](prompts/marketing/xiaohongshu-graphic-expert.md) | `zh` |
| 费曼学习法 / 英文翻译 | 费曼讲解器 | [learning/feynman-explainer.md](prompts/learning/feynman-explainer.md) | `zh` |
| XML 结构化提示词模板 | Anthropic XML 结构化任务模板 | [meta-prompt/anthropic-xml-structured-task-thinking-pattern.md](prompts/meta-prompt/anthropic-xml-structured-task-thinking-pattern.md) | `en` |
| LangGPT 角色框架模板 | LangGPT Role 标准模板 | [meta-prompt/langgpt-tpl-role-md.md](prompts/meta-prompt/langgpt-tpl-role-md.md) | `zh-en` |
| 结构化生图 / 信息图 | 结构化生图提示词模板 | [image/visual-brief.md](prompts/image/visual-brief.md) | `en` |
| 分镜与视频生成提示词 | 分镜脚本与视频生成提示词 | [video/shot-sequence.md](prompts/video/shot-sequence.md) | `zh` |
| 健康与日常计划 | 健身计划教练 | [lifestyle/fitness-coach.md](prompts/lifestyle/fitness-coach.md) | `zh` |

## 二、16 大分类总览与快速路由表

| 分类目录 | 中文名称 | 数量 | 主要二级子类 | 典型触发词 | 分类索引入口 |
| --- | --- | ---: | --- | --- | --- |
| `coding` | 编程开发与运维 | 364 | 前端界面 / 审查安全 / DevOps / 调试重构 | 代码、Bug、架构、Docker、SQL | [coding/INDEX.md](prompts/coding/INDEX.md) |
| `cursor-rules` | 编码规范 (Cursor Rules) | 250 | 前端全栈 / 后端语言 / AI工程 / 移动端 | Cursor、Next.js、FastAPI、Rust | [cursor-rules/INDEX.md](prompts/cursor-rules/INDEX.md) |
| `writing` | 写作与文本改写 | 109 | 公文文档 / 通用写作 / 故事诗歌 / 润色纠错 | 润色、改写、周报、演讲、邮件 | [writing/INDEX.md](prompts/writing/INDEX.md) |
| `extraction` | 信息提取与总结 | 90 | 结构化解析 / 安全情报 / 洞见摘要 | 总结、提炼、JSON抽取、会议纪要 | [extraction/INDEX.md](prompts/extraction/INDEX.md) |
| `thinking` | 深度思考与决策分析 | 81 | 战略决策 / 红队风险 / 批判性思维 | 批判思维、辩论、安全威胁、哲学 | [thinking/INDEX.md](prompts/thinking/INDEX.md) |
| `agent` | 单 Agent 与系统提示 | 16 | 开发运维 Agent / 领域助手 / 系统提示 | Agent、自动化、System Prompt | [agent/INDEX.md](prompts/agent/INDEX.md) |
| `multi-agent` | 多 Agent 协作 | 4 | 多角色协同与交接编排 | 多智能体、分工协作、Swarm | [multi-agent/INDEX.md](prompts/multi-agent/INDEX.md) |
| `research` | 调研与学术研究 | 71 | 学位论文全流程 / 文献综述 / 行业研究 | 论文、文献、调研、对比综述 | [research/INDEX.md](prompts/research/INDEX.md) |
| `data-analysis` | 数据分析与图表可视化 | 46 | 流程图架构图 / SQL分析 / 指标科学计算 | SQL、指标异动、Mermaid、Draw.io | [data-analysis/INDEX.md](prompts/data-analysis/INDEX.md) |
| `product` | 产品管理与效率办公 | 133 | 商业策划 / 需求项目管理 / 求职职场 | PRD、需求分析、简历、定价、面试 | [product/INDEX.md](prompts/product/INDEX.md) |
| `marketing` | 营销与内容运营 | 77 | SEO/GEO增长 / 品牌转化 / 自媒体爆款 | 小红书、公众号、SEO、GEO、文案 | [marketing/INDEX.md](prompts/marketing/INDEX.md) |
| `learning` | 学习辅导与双语翻译 | 121 | 学科导师 / 双语翻译 / 教学测评 | 翻译、英语、费曼、教案、学习 | [learning/INDEX.md](prompts/learning/INDEX.md) |
| `meta-prompt` | 元提示词与提示工程 | 77 | LangGPT框架 / 元提示生成 / 官方范式 | 元提示词、LangGPT、CoT、Few-Shot | [meta-prompt/INDEX.md](prompts/meta-prompt/INDEX.md) |
| `image` | 图像与视觉设计 | 534 | 摄影人像 / 概念场景 / 海报信息图 / 3D插画 | 生图、海报、摄影、信息图、3D | [image/INDEX.md](prompts/image/INDEX.md) |
| `video` | 视频与分镜脚本 | 82 | 图生视频 / 分镜商业短片 / 视频分析 | 视频、分镜、Sora、图生视频、脚本 | [video/INDEX.md](prompts/video/INDEX.md) |
| `lifestyle` | 生活服务、健康与创意娱乐 | 344 | 居家出行 / 健康饮食 / 趣味角色娱乐 | 健康、菜谱、旅行、游戏、生活 | [lifestyle/INDEX.md](prompts/lifestyle/INDEX.md) |

> 完整总索引与全部来源许可清单见 [`prompts/INDEX.md`](prompts/INDEX.md)。

## 三、四步检索与调用协议（Mode 1：默认优先）

1. **先查直达表**：用户需求直接匹配上方「高频王牌提示词直达表」时，直接读取该文件。
2. **两级索引定位**：若直达表未覆盖，根据「16 大分类路由表」选定 1–2 个分类，读取对应 `prompts/<category>/INDEX.md`（超长分类已按 35 KB 分页为 `INDEX-2.md` 等，单次读取即可看完；也可直接用关键词在 `prompts/<category>/INDEX*.md` 或 `prompts/*/*.md` 的 `tags:` 中检索）。
3. **按需加载卡片**：**只读取**命中的 1–3 个 `prompts/<category>/<slug>.md` 文件，不要批量读取无关文件。
4. **变量替换与交付**：
   - 将对话中已知的参数填入 `{{var}}`、`【...】` 或 `[...]` 占位符，未提供的必填变量保留清晰标注。
   - 若用户明确要「一条提示词」，交付整理好的可复制版本；若用户直接要求「执行该任务」，直接套用该提示词完成下游产出。
   - 保留原版正文语言（`en` 或 `zh`）以维持指令遵循度；若用户要求中文/英文版本，在不丢失约束的前提下翻译或改写交付。
   - 若有多个同等匹配的候选，简要列出 2–3 个供用户选择；无合适条目时进入 Mode 3。

## 四、新增收录与再分类（Mode 2）

1. 读取 [`prompts/_TEMPLATE.md`](prompts/_TEMPLATE.md) 与 [`prompts/INDEX.md`](prompts/INDEX.md)。
2. 在 `prompts/<category>/<slug>.md` 创建或移动卡片，完整填写 `id`、`title`、`original_title`、`category`、`subcategory`、`lang`、`tags`、`model`、`source`、`source_url`、`license`、`variables`。若正文含 ``` 代码块，外层使用 ````text`（或更多反引号）。
3. 同步更新目标分类的 `prompts/<category>/INDEX.md`（按二级子类分组）与 [`prompts/INDEX.md`](prompts/INDEX.md) 计数；若修改了高频直达条目或大类计数，一并更新本文件。

## 五、无匹配时的定制编写与改写（Mode 3）

1. **先判断直接起草还是澄清**：需求明确或用户要求跳过追问时直接起草；仅当关键方向未定（受众、角色拆分、单次 vs 持续维护）、核心信息缺失或需求存在明显冲突时，提出 1–3 个简洁问题并等待回复（该轮不附带占位提示词）。
2. **按需读取领域指南**：仅读取对应领域的 `references/*.md`：
   [Writing](references/writing.md) · [Image](references/image.md) · [Video](references/video.md) · [Coding](references/coding.md) · [Agent](references/agent.md) · [Multi-agent](references/multi-agent.md) · [Research](references/research.md) · [Data analysis](references/data-analysis.md)
3. **输出与沉淀**：返回一条清晰可复制的主提示词，并询问是否通过 Mode 2 收录进提示词库。
