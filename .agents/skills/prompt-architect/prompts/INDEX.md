# 提示词总索引 (Prompt Library Index)

> **当前共汇总收录 2412 条高质量开源提示词**（覆盖中文与英文原版提示词正文，统一补充中文标题、适用场景与双语检索标签）。
> **智能体两级快速检索协议**：
> 1. 先浏览下方分类索引表，确定最相关的 1–2 个分类目录（或直接在 `prompts/*/INDEX*.md` 中按关键词检索）。
> 2. 仅读取命中的 `<category>/INDEX.md`（超 260 条的分类已自动分页为 `INDEX-2.md` 等，单次读取即可完整加载），再按链接读取具体的 `<slug>.md` 并替换 `{{变量}}`。
> 3. **新增提示词**：复制 [`_TEMPLATE.md`](_TEMPLATE.md) 到对应分类目录，并同步更新该分类的 `INDEX.md` 与本总索引计数。

## 分类索引（15 个初步大类）

| 分类目录 | 中文名称 | 收录数量 | 索引入口 | 说明与典型场景 |
| --- | --- | ---: | --- | --- |
| `coding` | 编程开发 | 617 | [进入索引](coding/INDEX.md) / [第2页](coding/INDEX-2.md) / [第3页](coding/INDEX-3.md) / [第4页](coding/INDEX-4.md) / [第5页](coding/INDEX-5.md) / [第6页](coding/INDEX-6.md) | 代码生成、审查、调试、重构、测试、架构、Cursor Rules 框架规范 |
| `writing` | 写作改写 | 109 | [进入索引](writing/INDEX.md) | 文章创作、润色改写、公文邮件、故事文案、技术文档 |
| `extraction` | 信息提取与总结 | 88 | [进入索引](extraction/INDEX.md) | 长文摘要、核心洞见提取（Fabric extract/summarize）、结构化解析 |
| `thinking` | 思考与决策分析 | 72 | [进入索引](thinking/INDEX.md) | 批判性思维、论证检验、第一性原理、脑暴、推理框架、风险与安全分析 |
| `agent` | 单 Agent 工作流 | 20 | [进入索引](agent/INDEX.md) | 持续维护助手、自动化代理、Skill/Agent 定义、通用系统提示词 |
| `multi-agent` | 多 Agent 协作 | 4 | [进入索引](multi-agent/INDEX.md) | 多角色分工、编排流程、交接与评审协作 |
| `research` | 调研与学术研究 | 74 | [进入索引](research/INDEX.md) | 文献综述、学位论文撰写与润色、多源信息调研、对比分析 |
| `data-analysis` | 数据分析与可视化 | 40 | [进入索引](data-analysis/INDEX.md) | SQL、指标计算、异动诊断、Excel/BI、Mermaid/Draw.io 图表可视化 |
| `product` | 产品与效率办公 | 128 | [进入索引](product/INDEX.md) | PRD、项目管理、会议纪要、商业方案、简历面试与职场沟通 |
| `marketing` | 营销与内容运营 | 76 | [进入索引](marketing/INDEX.md) | SEO/GEO、社媒增长、课程营销、品牌推广与转化文案 |
| `learning` | 学习辅导与翻译 | 123 | [进入索引](learning/INDEX.md) | 费曼学习、AI 导师、语言学习、双语翻译、教育与记忆法 |
| `meta-prompt` | 元提示词与工程 | 74 | [进入索引](meta-prompt/INDEX.md) | 提示词生成/优化器、LangGPT 框架、提示词反编译、Prompt Engineering 方法 |
| `image` | 图像与视觉生成 | 396 | [进入索引](image/INDEX.md) / [第2页](image/INDEX-2.md) / [第3页](image/INDEX-3.md) / [第4页](image/INDEX-4.md) | AI 绘图、摄影、海报、信息图、UI/3D/插画（Nano Banana Pro 等） |
| `video` | 视频与分镜脚本 | 82 | [进入索引](video/INDEX.md) | 视频生成提示词、分镜时间轴、短视频与广告脚本 |
| `general` | 通用角色与待细分 | 509 | [进入索引](general/INDEX.md) / [第2页](general/INDEX-2.md) / [第3页](general/INDEX-3.md) / [第4页](general/INDEX-4.md) / [第5页](general/INDEX-5.md) | 角色扮演、生活助手、创意娱乐及其他待后续进一步细分的提示词 |

## 收录来源与开源协议

| 来源仓库 / 指南 | 收录条数 | 开源协议 | 仓库或文档链接 |
| --- | ---: | --- | --- |
| f/prompts.chat | 1140 | `CC0-1.0` | [f/prompts.chat](https://github.com/f/prompts.chat) |
| rockbenben/ChatGPT-Shortcut | 269 | `MIT` | [rockbenben/ChatGPT-Shortcut](https://github.com/rockbenben/ChatGPT-Shortcut) |
| danielmiessler/Fabric | 265 | `MIT` | [danielmiessler/Fabric](https://github.com/danielmiessler/Fabric) |
| PatrickJS/awesome-cursorrules | 255 | `CC0-1.0` | [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) |
| yaojingang/yao-open-prompts | 135 | `CC-BY-4.0` | [yaojingang/yao-open-prompts](https://github.com/yaojingang/yao-open-prompts) |
| YouMind-OpenLab/awesome-nano-banana-pro-prompts | 128 | `CC-BY-4.0` | [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) |
| xstongxue/best-prompts | 58 | `Apache-2.0` | [xstongxue/best-prompts](https://github.com/xstongxue/best-prompts) |
| AnonymousLeeJJ/awesome-ai-prompts | 48 | `CC0-1.0` | [AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) |
| mustvlad/ChatGPT-System-Prompts | 46 | `MIT` | [mustvlad/ChatGPT-System-Prompts](https://github.com/mustvlad/ChatGPT-System-Prompts) |
| langgptai/LangGPT | 36 | `Apache-2.0` | [langgptai/LangGPT](https://github.com/langgptai/LangGPT) |
| dair-ai/Prompt-Engineering-Guide | 17 | `MIT` | [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) |
| promptbetter (built-in) | 8 | `Apache-2.0` | promptbetter (built-in) |
| Anthropic Claude Code Guide | 2 | `官方文档` | [Anthropic Claude Code Guide](https://docs.anthropic.com/en/docs/claude-code/overview) |
| OpenAI Prompt Engineering Guide | 2 | `官方文档` | [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering) |
| Google Gemini Prompting Guide | 2 | `官方文档` | [Google Gemini Prompting Guide](https://ai.google.dev/gemini-api/docs/prompting-strategies) |
| Anthropic Prompting Guide | 1 | `官方文档` | [Anthropic Prompting Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags) |
