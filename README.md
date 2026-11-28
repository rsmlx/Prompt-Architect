# Prompt-Architect

一个面向 **Codex、Claude Code、Antigravity** 等强智能体助手的纯 Markdown 提示词框架扩展库（[`prompt-architect`](.agents/skills/prompt-architect/SKILL.md)）。

本项目从 **2,399 条**高星开源提示词与官方工程指南中提炼沉淀出 **16 份领域执行框架** + **6 份跨领域工程规范**，并保留全部 **16 个大类的 186 条精选原版案例**作为参考，让强智能体遵循统一的高效闭环工作：

```mermaid
flowchart LR
    A["1. 识别需求与交付模式"] --> B["2. 定位 16 类框架 + 6 份规范"]
    B --> C["3. 思考补充上下文并适配裁剪"]
    C --> D["4. 按框架执行 / 输出并自检"]
    B -. 按需参考 .-> E["186 条精选原版案例 (examples/)"]
```

## 为什么采用「框架 + 规范 + 精选案例」三层结构？

对已经具备强推理与代码/工具调用能力的 Codex 和 Claude 来说，直接堆砌上千条零散聊天框提示词不仅检索噪音大，其中的“请把代码贴给我”“你是世界大师”等旧写法还会拖慢执行效率。因此我们将库重构为三层：

1. **总控技能层（[`SKILL.md`](.agents/skills/prompt-architect/SKILL.md)）**：固化「识别需求 -> 找框架 -> 思考补充修改 -> 执行与自检」四步闭环与全局路由。
2. **提炼框架与规范层（[`frameworks/`](.agents/skills/prompt-architect/frameworks/INDEX.md)）**：
   - **6 份跨领域规范**（`standards/`）：覆盖 CO-STAR/RTF/RISEN/LangGPT/Fabric/XML 选型、上下文工程、CoT/ToT/Red-Teaming 防幻觉、JSON/Mermaid/Draw.io 输出契约、五维交付门禁与 Skill/Rules 编写规范；
   - **16 份领域框架**：覆盖开发、规范、写作、提炼、思考、Agent、多 Agent、研究、数据、产品、营销、学习、元提示、生图、视频与生活全类别，不砍任何分类，每份含核心骨架、思考适配清单、反模式禁令与自检标准。
3. **精选原版案例层（[`examples/`](.agents/skills/prompt-architect/examples/INDEX.md)）**：186 条按 16 类组织的原版中英文代表案例（中文 `94` 条、英文 `90` 条、中英双语 `2` 条），保留原始正文与完整开源出处，供智能体按需参考细节与版式。

## 如何接入智能体

- **当前仓库直接使用**：在支持 `.agents/skills/` 自动发现的智能体（Codex、Claude Code、Antigravity、Cursor 等）中打开本仓库即可自动识别 `$prompt-architect`。
- **添加到其他项目**：将 [`.agents/skills/prompt-architect/`](.agents/skills/prompt-architect/SKILL.md) 复制到目标项目的 `.agents/skills/prompt-architect/`。
- **全局安装（本地所有项目可用）**：复制到机器级技能目录（例如 `~/.gemini/config/skills/prompt-architect/`）。

## 16 大领域框架与精选案例导航

| 分类目录 | 中文名称 | 提炼框架 | 精选案例数量 | 案例索引 |
| --- | --- | --- | ---: | --- |
| `coding` | 编程开发与运维 | [coding.md](.agents/skills/prompt-architect/frameworks/coding.md) | 20 | [examples/coding](.agents/skills/prompt-architect/examples/coding/INDEX.md) |
| `cursor-rules` | 编码规范 (Cursor Rules) | [cursor-rules.md](.agents/skills/prompt-architect/frameworks/cursor-rules.md) | 14 | [examples/cursor-rules](.agents/skills/prompt-architect/examples/cursor-rules/INDEX.md) |
| `writing` | 写作与文本改写 | [writing.md](.agents/skills/prompt-architect/frameworks/writing.md) | 14 | [examples/writing](.agents/skills/prompt-architect/examples/writing/INDEX.md) |
| `extraction` | 信息提取与总结 | [extraction.md](.agents/skills/prompt-architect/frameworks/extraction.md) | 10 | [examples/extraction](.agents/skills/prompt-architect/examples/extraction/INDEX.md) |
| `thinking` | 深度思考与决策分析 | [thinking.md](.agents/skills/prompt-architect/frameworks/thinking.md) | 12 | [examples/thinking](.agents/skills/prompt-architect/examples/thinking/INDEX.md) |
| `agent` | 单 Agent 与系统提示 | [agent.md](.agents/skills/prompt-architect/frameworks/agent.md) | 8 | [examples/agent](.agents/skills/prompt-architect/examples/agent/INDEX.md) |
| `multi-agent` | 多 Agent 协作 | [multi-agent.md](.agents/skills/prompt-architect/frameworks/multi-agent.md) | 3 | [examples/multi-agent](.agents/skills/prompt-architect/examples/multi-agent/INDEX.md) |
| `research` | 调研与学术研究 | [research.md](.agents/skills/prompt-architect/frameworks/research.md) | 12 | [examples/research](.agents/skills/prompt-architect/examples/research/INDEX.md) |
| `data-analysis` | 数据分析与图表可视化 | [data-analysis.md](.agents/skills/prompt-architect/frameworks/data-analysis.md) | 11 | [examples/data-analysis](.agents/skills/prompt-architect/examples/data-analysis/INDEX.md) |
| `product` | 产品管理与效率办公 | [product.md](.agents/skills/prompt-architect/frameworks/product.md) | 15 | [examples/product](.agents/skills/prompt-architect/examples/product/INDEX.md) |
| `marketing` | 营销与内容运营 | [marketing.md](.agents/skills/prompt-architect/frameworks/marketing.md) | 11 | [examples/marketing](.agents/skills/prompt-architect/examples/marketing/INDEX.md) |
| `learning` | 学习辅导与双语翻译 | [learning.md](.agents/skills/prompt-architect/frameworks/learning.md) | 14 | [examples/learning](.agents/skills/prompt-architect/examples/learning/INDEX.md) |
| `meta-prompt` | 元提示词与提示工程 | [meta-prompt.md](.agents/skills/prompt-architect/frameworks/meta-prompt.md) | 13 | [examples/meta-prompt](.agents/skills/prompt-architect/examples/meta-prompt/INDEX.md) |
| `image` | 图像与视觉设计 | [image.md](.agents/skills/prompt-architect/frameworks/image.md) | 12 | [examples/image](.agents/skills/prompt-architect/examples/image/INDEX.md) |
| `video` | 视频与分镜脚本 | [video.md](.agents/skills/prompt-architect/frameworks/video.md) | 9 | [examples/video](.agents/skills/prompt-architect/examples/video/INDEX.md) |
| `lifestyle` | 生活服务、健康与创意娱乐 | [lifestyle.md](.agents/skills/prompt-architect/frameworks/lifestyle.md) | 8 | [examples/lifestyle](.agents/skills/prompt-architect/examples/lifestyle/INDEX.md) |

## 6 份跨领域经典框架与工程规范

- [经典提示词框架选型 (CO-STAR / RTF / RISEN / LangGPT / Fabric / XML)](.agents/skills/prompt-architect/frameworks/standards/prompt-frameworks.md)
- [强智能体上下文工程与执行规范](.agents/skills/prompt-architect/frameworks/standards/agent-context-engineering.md)
- [结构化推理、红队推演与防幻觉验证规范](.agents/skills/prompt-architect/frameworks/standards/reasoning-verification.md)
- [结构化输出与图表契约规范 (JSON / Mermaid / Draw.io / Excalidraw)](.agents/skills/prompt-architect/frameworks/standards/structured-output-spec.md)
- [交付前五维质量评分卡与自检门禁](.agents/skills/prompt-architect/frameworks/standards/eval-rubric-checklist.md)
- [Agent Skill、AGENTS.md 与开发规则编写规范](.agents/skills/prompt-architect/frameworks/standards/skill-and-rules-authoring.md)

## 精选案例来源与开源协议

全部案例均源自以下核验过许可协议的开源项目与官方指南（共 **186** 条精选原版案例）：

| 来源仓库 / 官方指南 | 精选条数 | 开源协议 |
| --- | ---: | --- |
| [AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) | 40 | `CC0-1.0` |
| [danielmiessler/Fabric](https://github.com/danielmiessler/Fabric) | 38 | `MIT` |
| [xstongxue/best-prompts](https://github.com/xstongxue/best-prompts) | 34 | `Apache-2.0` |
| [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | 17 | `CC0-1.0` |
| [f/prompts.chat](https://github.com/f/prompts.chat) | 16 | `CC0-1.0` |
| [yaojingang/yao-open-prompts](https://github.com/yaojingang/yao-open-prompts) | 15 | `CC-BY-4.0` |
| `promptbetter` 内置 starter prompts | 8 | `Apache-2.0` |
| [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) | 4 | `CC-BY-4.0` |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 3 | `MIT` |
| [langgptai/LangGPT](https://github.com/langgptai/LangGPT) | 2 | `Apache-2.0` |
| [rockbenben/ChatGPT-Shortcut](https://github.com/rockbenben/ChatGPT-Shortcut) | 1 | `MIT` |
| [mustvlad/ChatGPT-System-Prompts](https://github.com/mustvlad/ChatGPT-System-Prompts) | 1 | `MIT` |
| Anthropic / OpenAI / Google Gemini 官方工程指南精选模式 | 7 | `官方文档` |

## 目录结构

```text
.agents/skills/prompt-architect/
├── SKILL.md                     # 总控 Skill：四步闭环 + 16类框架路由 + 6份规范入口
├── frameworks/
│   ├── INDEX.md                 # 单页框架与规范总导航
│   ├── standards/               # 6 份跨领域经典框架与强智能体规范
│   └── <category>.md            # 16 份领域提炼执行框架
├── examples/
│   ├── INDEX.md                 # 精选案例总索引
│   ├── _TEMPLATE.md             # 案例卡片模板
│   └── <category>/              # 16 类精选原版案例（含各自 INDEX.md）
└── references/                  # V1 原始 8 类编写参考指南
```
