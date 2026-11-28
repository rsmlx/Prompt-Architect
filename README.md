# promptbetter

一个纯 Markdown、零依赖的个人提示词汇总库与 Agent Skill（`prompt-architect`）。现已从 GitHub 高星开源仓库与官方工程指南中汇总收录 **2,412 条高质量提示词**（覆盖英文原版 `2,107` 条、中文原版 `293` 条、中英双语 `12` 条），统一保留原版正文并补充中文标题、适用场景与双语检索标签，采用**两级渐进式索引**方便智能体快速查找与直接使用。

## 如何添加到智能体

- **当前仓库直接使用**：在支持 `.agents/skills/` 自动发现的智能体（如 Antigravity、Codex、Claude Code、Cursor 等）中打开本仓库，即可触发 `$prompt-architect` 或直接用自然语言检索、套用、收录提示词。
- **添加到其他项目**：将 [`.agents/skills/prompt-architect/`](.agents/skills/prompt-architect/SKILL.md) 整个目录复制到目标项目的 `.agents/skills/prompt-architect/`。
- **全局安装（本地所有项目可用）**：复制到机器级技能目录（例如 `~/.gemini/config/skills/prompt-architect/`）。

## 两级快速检索机制

面对上千条提示词时，智能体无需一次加载全部文件，只需按以下两步定位：

1. 读取总索引 [`.agents/skills/prompt-architect/prompts/INDEX.md`](.agents/skills/prompt-architect/prompts/INDEX.md)，确定目标分类目录；
2. 读取对应分类的 `INDEX.md`（超 260 条的大分类已自动分页为 `INDEX-2.md` 等，单页均小于 36 KB，可一次读完），按关键词或链接只加载命中的单条提示词文件并替换变量。

## 初步分类导航（共 15 类 / 2,412 条）

| 分类目录 | 中文名称 | 收录条数 | 分类索引入口 |
| --- | --- | ---: | --- |
| `coding` | 编程开发 | 617 | [coding/INDEX.md](.agents/skills/prompt-architect/prompts/coding/INDEX.md) |
| `general` | 通用角色与待细分 | 509 | [general/INDEX.md](.agents/skills/prompt-architect/prompts/general/INDEX.md) |
| `image` | 图像与视觉生成 | 396 | [image/INDEX.md](.agents/skills/prompt-architect/prompts/image/INDEX.md) |
| `product` | 产品与效率办公 | 128 | [product/INDEX.md](.agents/skills/prompt-architect/prompts/product/INDEX.md) |
| `learning` | 学习辅导与翻译 | 123 | [learning/INDEX.md](.agents/skills/prompt-architect/prompts/learning/INDEX.md) |
| `writing` | 写作改写 | 109 | [writing/INDEX.md](.agents/skills/prompt-architect/prompts/writing/INDEX.md) |
| `extraction` | 信息提取与总结 | 88 | [extraction/INDEX.md](.agents/skills/prompt-architect/prompts/extraction/INDEX.md) |
| `video` | 视频与分镜脚本 | 82 | [video/INDEX.md](.agents/skills/prompt-architect/prompts/video/INDEX.md) |
| `marketing` | 营销与内容运营 | 76 | [marketing/INDEX.md](.agents/skills/prompt-architect/prompts/marketing/INDEX.md) |
| `research` | 调研与学术研究 | 74 | [research/INDEX.md](.agents/skills/prompt-architect/prompts/research/INDEX.md) |
| `meta-prompt` | 元提示词与工程 | 74 | [meta-prompt/INDEX.md](.agents/skills/prompt-architect/prompts/meta-prompt/INDEX.md) |
| `thinking` | 思考与决策分析 | 72 | [thinking/INDEX.md](.agents/skills/prompt-architect/prompts/thinking/INDEX.md) |
| `data-analysis` | 数据分析与可视化 | 40 | [data-analysis/INDEX.md](.agents/skills/prompt-architect/prompts/data-analysis/INDEX.md) |
| `agent` | 单 Agent 工作流 | 20 | [agent/INDEX.md](.agents/skills/prompt-architect/prompts/agent/INDEX.md) |
| `multi-agent` | 多 Agent 协作 | 4 | [multi-agent/INDEX.md](.agents/skills/prompt-architect/prompts/multi-agent/INDEX.md) |

## 高频用法示例

1. **检索并套用现有提示词**
   > “帮我在提示词库里找一个代码审查或 Next.js 规范的提示词。”
   智能体会通过两级索引定位最匹配的文件，替你填入变量或直接执行。

2. **让智能体帮你收录新提示词**
   > “把下面这段提示词保存到库里，归到 product 分类并加上周报标签……”
   智能体会套用 [`prompts/_TEMPLATE.md`](.agents/skills/prompt-architect/prompts/_TEMPLATE.md) 创建标准卡片并同步更新两级索引。

3. **库里没有时定制编写**
   > “帮我新写一条用于调研竞品定价策略的提示词，要输出对比表格和出处。”
   智能体会按需参考 [`references/`](.agents/skills/prompt-architect/references/research.md) 下的领域指南现场编写，并支持一键存入库中。

## 收录来源与开源协议

所有开源仓库均已核验协议兼容性（仅收录 `CC0-1.0`、`MIT`、`Apache-2.0`、`CC-BY-4.0` 与官方公开指南，已过滤越狱/NSFW 等不安全条目并去重）：

| 来源仓库 / 官方指南 | 收录条数 | 开源协议 |
| --- | ---: | --- |
| [f/prompts.chat](https://github.com/f/prompts.chat)（精选高信号开发者/结构化/图像条目） | 1,140 | `CC0-1.0` |
| [rockbenben/ChatGPT-Shortcut](https://github.com/rockbenben/ChatGPT-Shortcut) | 269 | `MIT` |
| [danielmiessler/Fabric](https://github.com/danielmiessler/Fabric) | 265 | `MIT` |
| [PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules) | 255 | `CC0-1.0` |
| [yaojingang/yao-open-prompts](https://github.com/yaojingang/yao-open-prompts) | 135 | `CC-BY-4.0` |
| [YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) | 128 | `CC-BY-4.0` |
| [xstongxue/best-prompts](https://github.com/xstongxue/best-prompts)（含论文/公众号专题拆分子项） | 58 | `Apache-2.0` |
| [AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) | 48 | `CC0-1.0` |
| [mustvlad/ChatGPT-System-Prompts](https://github.com/mustvlad/ChatGPT-System-Prompts) | 46 | `MIT` |
| [langgptai/LangGPT](https://github.com/langgptai/LangGPT) | 36 | `Apache-2.0` |
| [dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide) | 17 | `MIT` |
| `promptbetter` 内置 starter prompts | 8 | `Apache-2.0` |
| Anthropic / OpenAI / Google Gemini 官方工程指南精选模式 | 7 | `官方文档` |

## 目录结构

```text
.agents/skills/prompt-architect/
├── SKILL.md                 # Skill 入口：两级索引检索 / 收录整理 / 定制编写
├── prompts/                 # 提示词汇总库（按 15 个初步分类存放）
│   ├── INDEX.md             # Level 1：分类导航总索引与来源清单
│   ├── _TEMPLATE.md         # 新增提示词标准模板
│   └── <category>/
│       ├── INDEX.md         # Level 2：该分类提示词索引（超 260 条自动分页）
│       └── <slug>.md        # 单条提示词卡片（YAML frontmatter + 原始正文 + 说明）
└── references/              # 8 类领域的提示词设计指南（定制编写时按需参考）
```
