# Prompt-Architect

一个纯 Markdown、零依赖的个人提示词汇总库与总控 Agent Skill（[`prompt-architect`](.agents/skills/prompt-architect/SKILL.md)）。现已从 GitHub 高星开源仓库与官方工程指南中汇总收录 **2,399 条高质量提示词**（覆盖英文原版 `2,095` 条、中文原版 `292` 条、中英双语 `12` 条），按 **16 个一级大类 + 54 个二级子类**精细归档，保留原版正文并补充中文标题、适用场景与双语检索标签，方便智能体接入后快速检索与调用。

## 如何添加到智能体

- **当前仓库直接使用**：在支持 `.agents/skills/` 自动发现的智能体（如 Antigravity、Codex、Claude Code、Cursor 等）中打开本仓库，即可触发 `$prompt-architect` 或直接用自然语言检索、调用、收录提示词。
- **添加到其他项目**：将 [`.agents/skills/prompt-architect/`](.agents/skills/prompt-architect/SKILL.md) 所在整个目录复制到目标项目的 `.agents/skills/prompt-architect/`。
- **全局安装（本地所有项目可用）**：复制到机器级技能目录（例如 `~/.gemini/config/skills/prompt-architect/`）。

## 总 Skill 与两级快速检索机制

总 Skill [`SKILL.md`](.agents/skills/prompt-architect/SKILL.md) 充当全库调度中枢：

1. **高频直达**：内置约 30 条跨领域王牌提示词直达链接，常规场景 1 次读取即可调用；
2. **一级分类路由**：读取总索引 [`.agents/skills/prompt-architect/prompts/INDEX.md`](.agents/skills/prompt-architect/prompts/INDEX.md) 定位目标大类与二级子类；
3. **二级分页索引**：读取对应分类的 `INDEX.md`（按二级子类分组，超长分类自动分页为 `INDEX-2.md` 等，单页均小于 35 KB），再只加载命中的单条提示词文件并替换变量。

## 16 大分类导航（共 2,399 条）

| 分类目录 | 中文名称 | 数量 | 主要二级子类 | 分类索引入口 |
| --- | --- | ---: | --- | --- |
| `image` | 图像与视觉设计 | 534 | 摄影人像 / 概念场景 / 海报信息图 / 3D插画 | [image/INDEX.md](.agents/skills/prompt-architect/prompts/image/INDEX.md) |
| `coding` | 编程开发与运维 | 364 | 前端界面 / 审查安全 / DevOps / 调试重构 | [coding/INDEX.md](.agents/skills/prompt-architect/prompts/coding/INDEX.md) |
| `lifestyle` | 生活服务、健康与创意娱乐 | 344 | 居家出行 / 健康饮食 / 趣味角色娱乐 | [lifestyle/INDEX.md](.agents/skills/prompt-architect/prompts/lifestyle/INDEX.md) |
| `cursor-rules` | 编码规范 (Cursor Rules) | 250 | 前端全栈 / 后端语言 / AI工程 / 移动端 | [cursor-rules/INDEX.md](.agents/skills/prompt-architect/prompts/cursor-rules/INDEX.md) |
| `product` | 产品管理与效率办公 | 133 | 商业策划 / 需求项目管理 / 求职职场 | [product/INDEX.md](.agents/skills/prompt-architect/prompts/product/INDEX.md) |
| `learning` | 学习辅导与双语翻译 | 121 | 学科导师 / 双语翻译 / 教学测评 | [learning/INDEX.md](.agents/skills/prompt-architect/prompts/learning/INDEX.md) |
| `writing` | 写作与文本改写 | 109 | 公文文档 / 通用写作 / 故事诗歌 / 润色纠错 | [writing/INDEX.md](.agents/skills/prompt-architect/prompts/writing/INDEX.md) |
| `extraction` | 信息提取与总结 | 90 | 结构化解析 / 安全情报 / 洞见摘要 | [extraction/INDEX.md](.agents/skills/prompt-architect/prompts/extraction/INDEX.md) |
| `thinking` | 深度思考与决策分析 | 81 | 战略决策 / 红队风险 / 批判性思维 | [thinking/INDEX.md](.agents/skills/prompt-architect/prompts/thinking/INDEX.md) |
| `video` | 视频与分镜脚本 | 82 | 图生视频 / 分镜商业短片 / 视频分析 | [video/INDEX.md](.agents/skills/prompt-architect/prompts/video/INDEX.md) |
| `marketing` | 营销与内容运营 | 77 | SEO/GEO增长 / 品牌转化 / 自媒体爆款 | [marketing/INDEX.md](.agents/skills/prompt-architect/prompts/marketing/INDEX.md) |
| `meta-prompt` | 元提示词与提示工程 | 77 | LangGPT框架 / 元提示生成 / 官方范式 | [meta-prompt/INDEX.md](.agents/skills/prompt-architect/prompts/meta-prompt/INDEX.md) |
| `research` | 调研与学术研究 | 71 | 学位论文全流程 / 文献综述 / 行业研究 | [research/INDEX.md](.agents/skills/prompt-architect/prompts/research/INDEX.md) |
| `data-analysis` | 数据分析与图表可视化 | 46 | 流程图架构图 / SQL分析 / 指标科学计算 | [data-analysis/INDEX.md](.agents/skills/prompt-architect/prompts/data-analysis/INDEX.md) |
| `agent` | 单 Agent 与系统提示 | 16 | 开发运维 Agent / 领域助手 / 系统提示 | [agent/INDEX.md](.agents/skills/prompt-architect/prompts/agent/INDEX.md) |
| `multi-agent` | 多 Agent 协作 | 4 | 多角色协同与交接编排 | [multi-agent/INDEX.md](.agents/skills/prompt-architect/prompts/multi-agent/INDEX.md) |

## 高频用法示例

1. **检索并套用现有提示词**
   > “帮我在提示词库里找一个代码审查或 Next.js 规范的提示词。”
   智能体会优先命中总 Skill 高频表或两级索引，定位最匹配的文件并填入你的参数。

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
| [f/prompts.chat](https://github.com/f/prompts.chat)（精选高信号开发者/结构化/图像条目） | 1,132 | `CC0-1.0` |
| [danielmiessler/Fabric](https://github.com/danielmiessler/Fabric) | 265 | `MIT` |
| [rockbenben/ChatGPT-Shortcut](https://github.com/rockbenben/ChatGPT-Shortcut) | 264 | `MIT` |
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
├── SKILL.md                 # 总 Skill：高频直达表 + 16类路由表 + 检索/收录/定制协议
├── prompts/                 # 提示词汇总库（按 16 大类 + 54 个二级子类存放）
│   ├── INDEX.md             # Level 1：16 类导航总索引与来源清单
│   ├── _TEMPLATE.md         # 新增提示词标准模板
│   └── <category>/
│       ├── INDEX.md         # Level 2：按二级子类分组的分类索引（超长自动分页）
│       └── <slug>.md        # 单条提示词卡片（YAML frontmatter + 原始正文 + 说明）
└── references/              # 8 类领域的提示词设计指南（定制编写时按需参考）
```
