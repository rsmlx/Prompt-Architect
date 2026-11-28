# 编程开发与运维 (`coding`) — 精选原版案例

> 本分类精选收录 **20** 条代表性原版提示词案例（对应主框架：[../../frameworks/coding.md](../../frameworks/coding.md) · [← 返回案例总索引](../INDEX.md)）。

| 案例名称 | 二级子类 | 核心用途 / 场景 | 语言 | 来源 |
| --- | --- | --- | --- | --- |
| [代码审查（按风险分级）](code-review.md) | 代码审查与安全 | 对提交变更、PR 或指定代码模块执行只读审查，按影响严重程度输出定位精确的问题与验证建议。 | `zh` | promptbetter (built-in) |
| [Code Review Excellence](code-review-excellence-prompt.md) | 代码审查与安全 | 提供全面的代码审查指导，覆盖 React 19、Vue 3、Rust、TypeScript、Java、Python、C/C++ 等，帮助发现… | `zh` | xstongxue/best-prompts |
| [Bug 修复](dev-bug-fix-prompt.md) | 测试调试与重构 | 开发流程五步法的第五步。先分析问题，生成按优先级排序的多种修复方案，然后自动依次尝试，成功即停止。 用户提到「bug」「报错」「崩溃」「异常」… | `zh` | xstongxue/best-prompts |
| [方案设计](dev-design-prompt.md) | 架构设计与系统实现 | 开发流程四步法的第二步。基于需求文档设计可落地的技术方案，为代码实现提供蓝图。 用户提到「方案设计」「技术设计」「架构设计」「怎么实现」；用户… | `zh` | xstongxue/best-prompts |
| [代码实现](dev-implementation-prompt.md) | 前端与界面开发 | 开发流程四步法的第三步。基于技术方案进行编码，遵循最佳实践，输出可运行的代码。 用户提到「代码实现」「开始写代码」「帮我实现」「写一下」；用户… | `zh` | xstongxue/best-prompts |
| [代码审查](dev-review-prompt.md) | 代码审查与安全 | 开发流程四步法的第四步。对实现的代码进行质量检查，发现潜在问题并提出改进建议。 用户提到「代码审查」「Review」「检查代码」「看看有没有问… | `zh` | xstongxue/best-prompts |
| [前端界面设计生成](frontend-design-prompt.md) | 前端与界面开发 | 创建具有高设计品质、可交付生产的前端界面，规避「AI 通用审美」，产出有创意、打磨到位的代码与设计。 Web 组件、页面、应用（官网、落地页、… | `zh` | xstongxue/best-prompts |
| [代码生成·项目整体梳理](codegen-project-overview-prompt.md) | 架构设计与系统实现 | 按用户提供的「项目梳理格式」或文档结构，基于当前项目代码与仓库信息生成项目整体梳理内容。 用户提供项目梳理的格式、大纲或模板，希望按该格式基于… | `zh` | xstongxue/best-prompts |
| [代码生成·项目重点问题](codegen-project-key-issues-prompt.md) | 测试调试与重构 | 基于当前项目代码与文档，识别并整理项目的「重点问题」：技术难点、设计决策、待解决问题、风险点等。 用户希望梳理「重点问题」「技术难点」「待解决… | `zh` | xstongxue/best-prompts |
| [Claude Code 工作流 · 代码库探索与架构决策 (Discover & ADR)](claude-code-discover-architecture-decision-recor.md) | 测试调试与重构 | 用于接手陌生代码库或发起重大架构改动前，先只读梳理架构边界、关键路径与 ADR 决策选项。 | `en` | Anthropic Claude Code Guide |
| [Claude Code 工作流 · 测试驱动开发 (TDD Red-Green-Refactor)](claude-code-test-driven-development-workflow.md) | 前端与界面开发 | 让编程智能体严格遵循「先写失败测试 -> 最小实现 -> 重构并全量验证」的工程节奏。 | `en` | Anthropic Claude Code Guide |
| [OpenAI 指南 · 分隔符与可控结构化输出 (JSON Schema)](openai-delimiter-structured-json-extraction.md) | 通用编程辅助 | 参考 OpenAI 官方分隔符与确定性结构化输出规范，将非结构化文本精准解析为固定 JSON。 | `en` | OpenAI Prompt Engineering G… |
| [技术方案架构师](solution-architect.md) | 架构设计与系统实现 | 为需求设计技术方案并权衡取舍 | `zh` | AnonymousLeeJJ/awesome-ai-p… |
| [报错调试助手](debug-assistant.md) | 测试调试与重构 | 系统化定位 bug 根因而非表象 | `zh` | AnonymousLeeJJ/awesome-ai-p… |
| [单元测试生成](unit-test-generator.md) | 测试调试与重构 | 为函数生成覆盖边界的测试用例 | `zh` | AnonymousLeeJJ/awesome-ai-p… |
| [API 文档撰写](api-doc-writer.md) | 架构设计与系统实现 | 为接口生成规范的 API 文档 | `zh` | AnonymousLeeJJ/awesome-ai-p… |
| [Git 提交信息生成](commit-message-generator.md) | DevOps 与终端运维 | 按 Conventional Commits 规范写提交信息 | `zh-en` | AnonymousLeeJJ/awesome-ai-p… |
| [审查代码 (Review Code)](fabric-review-code.md) | 代码审查与安全 | 适用于「编程开发与运维」场景（来源：Fabric）：Performs a comprehensive code review, providi… | `en` | danielmiessler/Fabric |
| [分析日志 (Analyze Logs)](fabric-analyze-logs.md) | 前端与界面开发 | 适用于「编程开发与运维」场景（来源：Fabric）：Analyse server log files to identify patterns… | `en` | danielmiessler/Fabric |
| [解释代码 (Explain Code)](fabric-explain-code.md) | 代码审查与安全 | 适用于「编程开发与运维」场景（来源：Fabric）：Explains code, security tool output, configur… | `en` | danielmiessler/Fabric |
