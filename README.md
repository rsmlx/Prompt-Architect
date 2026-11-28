# promptbetter

一个纯 Markdown、零依赖的个人提示词汇总库与 Agent Skill（`prompt-architect`），方便将常用提示词按分类整理后，让智能体通过单文件索引快速检索、填充变量并直接使用。

## 如何添加到智能体

- **当前仓库直接使用**：在支持 `.agents/skills/` 自动发现的智能体（如 Antigravity、Codex、Claude Code 等）中打开本仓库，即可触发 `$prompt-architect` 或直接用自然语言调用。
- **添加到其他项目**：将 [`.agents/skills/prompt-architect/`](.agents/skills/prompt-architect/SKILL.md) 所在目录复制到目标项目的 `.agents/skills/prompt-architect/`。
- **全局安装（本地所有项目可用）**：复制到机器级技能目录（例如 `~/.gemini/config/skills/prompt-architect/`）。

## 高频用法示例

1. **检索并套用现有提示词**
   > “帮我找一个代码审查的提示词，用来看 `src/auth/` 目录，重点查安全风险。”
   智能体会先读取总索引 [`prompts/INDEX.md`](.agents/skills/prompt-architect/prompts/INDEX.md)，再按需加载命中的单条提示词并填好变量返回给你（或直接执行）。

2. **让智能体帮你收录新提示词**
   > “把下面这段周报整理提示词保存到提示词库里，归到 writing 分类，加上周报、汇报标签……”
   智能体会套用 [`prompts/_TEMPLATE.md`](.agents/skills/prompt-architect/prompts/_TEMPLATE.md) 生成文件并自动更新索引表。

3. **库里没有时定制编写**
   > “帮我新写一条用于调研竞品定价策略的提示词，要输出对比表格和出处。”
   当索引中没有合适条目时，智能体会参考 [`references/`](.agents/skills/prompt-architect/references/research.md) 下的领域设计指南现场编写，并询问是否需要存入提示词库。

## 手动维护提示词

1. 复制 [`.agents/skills/prompt-architect/prompts/_TEMPLATE.md`](.agents/skills/prompt-architect/prompts/_TEMPLATE.md) 到对应分类目录（如 `prompts/coding/my-prompt.md`），也可随时新建自定义分类文件夹。
2. 填写 YAML frontmatter（`id`、`title`、`category`、`tags`、`model`、`variables`）及 `## 提示词正文`（变量统一用 `{{var}}` 占位）。
3. 在 [`.agents/skills/prompt-architect/prompts/INDEX.md`](.agents/skills/prompt-architect/prompts/INDEX.md) 表格中追加一行索引记录。

## 目录结构

```text
.agents/skills/prompt-architect/
├── SKILL.md                 # Skill 入口：检索优先 / 收录新提示词 / 定制编写
├── prompts/                 # 提示词汇总库（按分类存放）
│   ├── INDEX.md             # 单文件快速检索总索引
│   ├── _TEMPLATE.md         # 新增提示词标准模板
│   ├── writing/             # 写作与文本改写
│   ├── coding/              # 代码实现与只读审查
│   ├── agent/               # 单 Agent 工作流
│   ├── multi-agent/         # 多 Agent 协作
│   ├── research/            # 资料调研与综述
│   ├── data-analysis/       # 数据指标与异动诊断
│   ├── image/               # 静态图像生成
│   └── video/               # 视频分镜与生成
└── references/              # 8 类领域的提示词设计指南（定制编写时按需参考）
```
