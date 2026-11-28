# 元提示词与提示工程 (`meta-prompt`) — 精选原版案例

> 本分类精选收录 **13** 条代表性原版提示词案例（对应主框架：[../../frameworks/meta-prompt.md](../../frameworks/meta-prompt.md) · [← 返回案例总索引](../INDEX.md)）。

| 案例名称 | 二级子类 | 核心用途 / 场景 | 语言 | 来源 |
| --- | --- | --- | --- | --- |
| [Anthropic 官方模板 · XML 结构化任务与思考标签](anthropic-xml-structured-task-thinking-pattern.md) | LangGPT 结构化框架 | 使用 XML 标签清晰隔离上下文、指令、示例与输出格式，并引导模型先推理再作答（适合 Claude 及长上下文模型）。 | `en` | Anthropic Prompting Guide |
| [Google Gemini 指南 · Few-Shot 少样本风格与格式对齐](google-gemini-few-shot-classification-formatting.md) | 官方指南与经典范式 | 使用 2–3 组清晰一致的输入输出示例（Few-Shot）稳定分类、改写或格式转换任务的输出格式。 | `en` | Google Gemini Prompting Gui… |
| [Skill 创建指南](skill-create-prompt.md) | 元提示词与提示词生成器 | 引导用户创建有效的 Cursor Agent Skills。当用户需要创建、编写或撰写新 Skill，或询问 Skill 结构、最佳实践、SK… | `zh` | xstongxue/best-prompts |
| [智能元提示词生成系统](interactive-rtf-meta-prompt-system.md) | LangGPT 结构化框架 | 本提示词用高质量生成一套提示词，使用时直接复制提示词到AI平台，AI会引导你进行信息补充，从而生成一套高质量RTF结构化框架提示词。 | `zh` | yaojingang/yao-open-prompts |
| [文章反编译：结构与风格逆向分析](article-reverse-engineering.md) | LangGPT 结构化框架 | RTF框架，专业的文章逆向工程分析工具，能够深度解构文章结构、风格和格式特征，生成高度可复用的提示词模板；三层递进式逆向分析（深度解构→模式抽… | `zh` | yaojingang/yao-open-prompts |
| [图片反编译：RTF通用提示词](image-reverse-engineering.md) | LangGPT 结构化框架 | 上传参考图片，精确分析设计参数（宽高比、字体、色彩、布局、视觉元素），自动生成个性化RTF提示词，实现90%+还原度的图片反编译。 | `zh` | yaojingang/yao-open-prompts |
| [生成模式 (Create Pattern)](fabric-create-pattern.md) | 元提示词与提示词生成器 | 适用于「元提示词与提示工程」场景（来源：Fabric）：Extracts, organizes, and formats LLM/AI pro… | `en` | danielmiessler/Fabric |
| [优化提示词 (Improve Prompt)](fabric-improve-prompt.md) | 元提示词与提示词生成器 | 适用于「元提示词与提示工程」场景（来源：Fabric）：Improves an LLM/AI prompt by applying exper… | `en` | danielmiessler/Fabric |
| [LangGPT 模板 · Role.md](langgpt-tpl-role-md.md) | LangGPT 结构化框架 | LangGPT 官方结构化提示词框架模板（Role.md），用于快速构建 Role/Profile/Rules/Workflow 风格提示词。 | `en` | langgptai/LangGPT |
| [LangGPT 模板 · autoGPT.md](langgpt-tpl-autogpt-md.md) | LangGPT 结构化框架 | LangGPT 官方结构化提示词框架模板（autoGPT.md），用于快速构建 Role/Profile/Rules/Workflow 风格提… | `en` | langgptai/LangGPT |
| [提示工程范式 · Few-Shot Prompting](peg-few-shot-prompting.md) | 官方指南与经典范式 | 适用于「元提示词与提示工程」场景（来源：Prompt-Engineering-Guide）：While large-language mode… | `en` | dair-ai/Prompt-Engineering-… |
| [提示工程范式 · Zero-Shot CoT](peg-zero-shot-cot.md) | 官方指南与经典范式 | 适用于「元提示词与提示工程」场景（来源：Prompt-Engineering-Guide）：One recent idea that came… | `en` | dair-ai/Prompt-Engineering-… |
| [提示工程范式 · Reliability](peg-reliability.md) | 官方指南与经典范式 | 适用于「元提示词与提示工程」场景（来源：Prompt-Engineering-Guide）：We have seen already how… | `en` | dair-ai/Prompt-Engineering-… |
