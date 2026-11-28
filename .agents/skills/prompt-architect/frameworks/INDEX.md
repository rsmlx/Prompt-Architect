# 提示词与工程框架总导航 (Frameworks Index)

> 本目录是 **Codex / Claude / Antigravity 强智能体**的核心知识底座：涵盖 **6 份跨领域通用规范** 与 **16 份全领域提炼执行框架**（附带 `186` 条原版高分案例索引）。
> 使用逻辑：**识别需求 -> 读取对应 `frameworks/<category>.md`（+ 所需 `standards/*.md`）-> 思考补充上下文并裁剪冗余 -> 按框架执行并自检交付**。

## 一、跨领域经典框架与强智能体规范 (`standards/`)

| 规范文档 | 核心内容 | 何时加载 |
| --- | --- | --- |
| [prompt-frameworks.md](standards/prompt-frameworks.md) | CO-STAR / RTF / RISEN / CRISPE / LangGPT / Fabric / Anthropic XML 选型与骨架 | 需要从零构造、重构或对比多种提示词结构时 |
| [agent-context-engineering.md](standards/agent-context-engineering.md) | 先读后改、渐进披露、范围边界与聊天提示词向强智能体动作的升级规范 | 所有需要读写代码、跑命令或执行多步工具的任务 |
| [reasoning-verification.md](standards/reasoning-verification.md) | CoT / ToT / ReAct / Red-Teaming / DSRP 与事实分层防幻觉铁律 | 复杂架构决策、深度调研、逻辑审计与风险推演时 |
| [structured-output-spec.md](standards/structured-output-spec.md) | JSON / YAML / 表格 / Mermaid / Draw.io / Excalidraw / 审查报告契约 | 下游需要严格格式解析、画图或标准化交付物时 |
| [eval-rubric-checklist.md](standards/eval-rubric-checklist.md) | 目标对齐、事实保真、约束自洽、去冗余、可验证性五维门禁 | 任何复杂任务或定制提示词最终输出前 10 秒自检 |
| [skill-and-rules-authoring.md](standards/skill-and-rules-authoring.md) | `SKILL.md`、`AGENTS.md`、`.cursorrules`/`.mdc` 编写与互转规范 | 沉淀团队工作流、创建 Skill 或项目规范文件时 |

## 二、16 大领域提炼执行框架

| 分类目录 | 领域框架 | 核心骨架要点 | 精选案例入口 |
| --- | --- | --- | --- |
| `coding` | [coding.md](coding.md) | Discover->ADR->TDD 闭环 · 三步排错自迭代 · 风险分级只读审查 | [examples/coding (20)](../examples/coding/INDEX.md) |
| `cursor-rules` | [cursor-rules.md](cursor-rules.md) | Glob 作用域 · WHY-Oriented 规范 · 版本防坑与反过度工程 | [examples/cursor-rules (14)](../examples/cursor-rules/INDEX.md) |
| `writing` | [writing.md](writing.md) | CO-STAR 写作 · 事实保真缺项标注 · 三步范文风格逆向提取 | [examples/writing (14)](../examples/writing/INDEX.md) |
| `extraction` | [extraction.md](extraction.md) | Fabric 高密度分节提炼 · 会议/Diff/论文摘要 · 低幻觉 Schema 抽取 | [examples/extraction (10)](../examples/extraction/INDEX.md) |
| `thinking` | [thinking.md](thinking.md) | 论断证据审计与谬误扫描 · 红队压力推演 · DSRP 系统思考 | [examples/thinking (12)](../examples/thinking/INDEX.md) |
| `agent` | [agent.md](agent.md) | 触发受理 -> 权限边界 -> 异常处理 -> 实测验收与人工交接闭环 | [examples/agent (8)](../examples/agent/INDEX.md) |
| `multi-agent` | [multi-agent.md](multi-agent.md) | CPIR 四角色职责与写入隔离 · 交接契约 · 2 轮收敛升级机制 | [examples/multi-agent (3)](../examples/multi-agent/INDEX.md) |
| `research` | [research.md](research.md) | 循证对比四层证据分离 · 可追溯引文 · 学位论文先做后写流水线 | [examples/research (12)](../examples/research/INDEX.md) |
| `data-analysis` | [data-analysis.md](data-analysis.md) | 分子分母口径与质量校验 · 描述vs因果边界 · 图表源码严格契约 | [examples/data-analysis (11)](../examples/data-analysis/INDEX.md) |
| `product` | [product.md](product.md) | 需求拆解与验收标准 · PRD/User Story · STAR 简历与会议纪要 | [examples/product (15)](../examples/product/INDEX.md) |
| `marketing` | [marketing.md](marketing.md) | 卖点利益转化 · 平台原生爆款钩子 · GEO 生成式引擎引用优化 | [examples/marketing (11)](../examples/marketing/INDEX.md) |
| `learning` | [learning.md](learning.md) | 费曼直觉精讲 · 苏格拉底单步追问 · 康奈尔/SQ3R 与闪卡测验 | [examples/learning (14)](../examples/learning/INDEX.md) |
| `meta-prompt` | [meta-prompt.md](meta-prompt.md) | 五步诊断重构 · 文章/图片逆向反编译 · 多模型风格适配与 Skill 互转 | [examples/meta-prompt (13)](../examples/meta-prompt/INDEX.md) |
| `image` | [image.md](image.md) | 六要素自然语言生图公式 · 参考特征保留 · 信息图/Draw.io 商业视觉 | [examples/image (12)](../examples/image/INDEX.md) |
| `video` | [video.md](video.md) | 全局视觉锚点 · 严格相加镜头时间轴 · I2V 与 3 秒钩子口播 | [examples/video (9)](../examples/video/INDEX.md) |
| `lifestyle` | [lifestyle.md](lifestyle.md) | 个人约束先行采集 · 多线并行生活排程 · 专业边界免责声明 | [examples/lifestyle (8)](../examples/lifestyle/INDEX.md) |
