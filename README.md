<a id="top"></a>

<div align="center">

<img src="assets/hero-banner.png" alt="Prompt-Architect Hero Banner" width="100%" />

<h1>Prompt-Architect</h1>

<p>
  <strong>面向 Codex · Claude Code · Antigravity · Cursor 等强智能体的纯 Markdown 认知框架扩展库</strong>
</p>

<p>
  <em>框架优先 · 案例按需 · 先思后行 —— 从 2,399 条高星开源提示词与官方工程指南中提炼沉淀</em>
</p>

<p>
  <strong>简体中文</strong> &nbsp;·&nbsp; <a href="README_EN.md">English</a>
</p>

<p>
  <a href="#domain-frameworks"><img src="https://img.shields.io/badge/Domain_Frameworks-16-0EA5E9?style=for-the-badge&logo=blueprint&logoColor=white" alt="16 Domain Frameworks" /></a>
  <a href="#engineering-standards"><img src="https://img.shields.io/badge/Engineering_Standards-6-06B6D4?style=for-the-badge&logo=readthedocs&logoColor=white" alt="6 Engineering Standards" /></a>
  <a href="#domain-frameworks"><img src="https://img.shields.io/badge/Curated_Examples-186-6366F1?style=for-the-badge&logo=bookstack&logoColor=white" alt="186 Curated Examples" /></a>
  <a href="#structure"><img src="https://img.shields.io/badge/Format-Pure_Markdown-10B981?style=for-the-badge&logo=markdown&logoColor=white" alt="Pure Markdown" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache_2.0-F59E0B?style=for-the-badge&logo=apache&logoColor=white" alt="Apache-2.0 License" /></a>
</p>

<p>
  <a href="#architecture">核心架构</a> &nbsp;·&nbsp;
  <a href="#workflow">四步闭环</a> &nbsp;·&nbsp;
  <a href="#quick-start">快速接入</a> &nbsp;·&nbsp;
  <a href="#usage-examples">使用示例</a> &nbsp;·&nbsp;
  <a href="#domain-frameworks">16 大领域框架</a> &nbsp;·&nbsp;
  <a href="#engineering-standards">6 份工程规范</a> &nbsp;·&nbsp;
  <a href="#credits">开源致谢</a>
</p>

</div>

---

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🧭 2,399 → 16 全领域框架提炼</h3>
      不砍任何分类，将 2,399 条高星开源提示词与官方工程指南提炼为 <strong>16 份领域执行框架</strong>，每份均包含核心骨架、思考适配清单、反模式禁令与自检门禁。
    </td>
    <td width="50%" valign="top">
      <h3>📐 6 份跨领域工程规范</h3>
      沉淀 <strong>CO-STAR / LangGPT / XML</strong> 选型、上下文工程、红队防幻觉验证、<strong>JSON / Mermaid / Draw.io</strong> 输出契约、五维评分卡与 <code>SKILL.md</code> 编写规范。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📚 186 条双语精选原版案例</h3>
      按 16 大类精准归档（中文 <code>94</code> 条、英文 <code>90</code> 条、中英双语 <code>2</code> 条），保留原始正文与完整开源出处，仅在需要细分版式时按需加载。
    </td>
    <td width="50%" valign="top">
      <h3>⚡ 零依赖原生自动发现</h3>
      纯 Markdown 组织，支持 <code>.agents/skills/</code> 自动发现机制，开箱接入 <strong>Codex、Claude Code、Antigravity、Cursor</strong>，无需任何运行时、数据库或额外脚本。
    </td>
  </tr>
</table>

---

<a id="architecture"></a>

## 🏛️ 核心架构：为什么采用「框架 + 规范 + 精选案例」三层设计？

对已经具备强推理、代码读写与终端工具调用能力的强智能体而言，直接堆砌上千条零散聊天框提示词不仅检索噪音极大，其中的“请把代码贴给我”“你是世界级大师”等旧范式还会拖慢执行效率。因此，我们将知识库重构为**渐进式披露的三层认知架构**：

<div align="center">
  <img src="assets/architecture-overview.png" alt="Prompt-Architect Three-Layer Architecture" width="94%" />
</div>

| 对比维度 | 传统零散提示词合集 | Prompt-Architect 三层认知架构 |
| :--- | :--- | :--- |
| **检索噪音与上下文开销** | 全量堆砌数百上千条模板，命中率低且挤占上下文窗口 | **总控按意图精准路由**，默认只读取 1 份提炼框架（约数十行），案例按需懒加载 |
| **强智能体能力适配** | 停留在“请粘贴代码 / 假设你是专家”的聊天框假设 | 自动将聊天话术升级为 **先读后改、真实工具调用、终端实测验证** |
| **防幻觉与交付稳定性** | 缺乏统一格式约束与质量门禁，输出质量高度依赖临场发挥 | 内置 **四层证据分离、结构化输出契约、交付前五维门禁** 强制护航 |
| **任务意图双轨分流** | 经常混淆“帮我干活”与“帮我写一条 Prompt” | 显式区分 **模式 A（直接执行产出）** 与 **模式 B（输出可复用 Prompt）** |

- **第 1 层 · 总控技能路由层（[`SKILL.md`](.agents/skills/prompt-architect/SKILL.md)）**：固化「识别需求 → 检索框架 → 思考补充与适配 → 按框架执行与自检」四步认知闭环与 16 类全局路由。
- **第 2 层 · 提炼框架与工程规范层（[`frameworks/INDEX.md`](.agents/skills/prompt-architect/frameworks/INDEX.md)）**：由 **16 份领域执行框架** 与 **6 份跨领域通用规范**（`standards/`）构成核心执行骨架。
- **第 3 层 · 精选原版案例库（[`examples/INDEX.md`](.agents/skills/prompt-architect/examples/INDEX.md)）**：精选 **186 条**高信噪比原版案例，保留完整来源与开源协议，仅在需要现成模板或行业话术时按需查阅 1–2 篇。

---

<a id="workflow"></a>

## 🔄 核心四步认知闭环（Core 4-Stage Loop）

接到任何开发、分析、写作、研究、规划或多媒体任务时，智能体严格按以下闭环运行：

```mermaid
flowchart LR
    S1["1. 识别需求<br/>判别模式 A / B · 定位主领域"] --> S2["2. 检索框架<br/>加载 1 份领域框架 + 所需规范"]
    S2 -. 按需查阅 1-2 篇 .-> EX["186 条精选原版案例<br/>(examples/)"]
    S2 --> S3["3. 思考补充与适配<br/>注入真实上下文 · 裁剪冗余"]
    S3 --> S4{"4. 交付模式分流"}
    S4 -- "模式 A：直接执行" --> MA["工具实操 · 本地实测<br/>五维门禁自检交付"]
    S4 -- "模式 B：交付 Prompt" --> MB["输出自包含模板<br/>含 {{variables}} · 绝不越权执行"]

    classDef stepNode fill:#0F172A,stroke:#38BDF8,stroke-width:1.5px,color:#F8FAFC
    classDef gateNode fill:#1E1B4B,stroke:#818CF8,stroke-width:1.5px,color:#F8FAFC
    classDef outA fill:#064E3B,stroke:#34D399,stroke-width:1.5px,color:#ECFDF5
    classDef outB fill:#451A03,stroke:#F59E0B,stroke-width:1.5px,color:#FEF3C7
    classDef exNode fill:#1E293B,stroke:#64748B,stroke-width:1px,stroke-dasharray:4 4,color:#CBD5E1

    class S1,S2,S3 stepNode
    class S4 gateNode
    class MA outA
    class MB outB
    class EX exNode
```

| 阶段 | 核心动作 | 关键工程护栏 |
| :--- | :--- | :--- |
| **Step 1 · 识别需求** | 区分 **模式 A（直接执行产出）** 与 **模式 B（交付可复用 Prompt）**，定位 1 个主领域 | 跨领域复杂任务最多叠加 1 个辅领域或 1–2 份跨领域规范，拒绝盲目全量加载 |
| **Step 2 · 检索框架** | 优先读取命中的 1 份 [`frameworks/<category>.md`](.agents/skills/prompt-architect/frameworks/INDEX.md) | 仅当需要细分版式（如 Draw.io XML、特定栈 `.mdc` 规则）时再查阅 `examples/` |
| **Step 3 · 思考与适配** | 注入工作区真实上下文，把聊天提示词升级为智能体工具动作 | **严禁机械照搬原话术**；核心方向冲突或高风险操作前先提 1–3 个澄清问题 |
| **Step 4 · 执行与自检** | 模式 A 严格运行本地实测；模式 B 输出自包含定制代码块 | 交付前强制过一遍 [`eval-rubric-checklist.md`](.agents/skills/prompt-architect/frameworks/standards/eval-rubric-checklist.md) 五维门禁 |

---

<a id="quick-start"></a>

## 🚀 快速接入智能体（Quick Start）

> [!TIP]
> 支持 `.agents/skills/` 自动发现规范的智能体（**Codex、Claude Code、Antigravity、Cursor** 等）在打开包含本 Skill 目录的仓库后，即可自动识别并按 `$prompt-architect` 路由触发，无需任何额外配置或依赖安装。

### 方式 1：在本仓库中直接体验
```bash
git clone https://github.com/rsmlx/Prompt-Architect.git
cd Prompt-Architect
# 在 Codex / Claude Code / Antigravity 中打开当前目录即可直接唤醒 prompt-architect
```

### 方式 2：集成到任意现有项目
```bash
# 将 <YOUR_PROJECT> 替换为你的目标仓库路径
mkdir -p <YOUR_PROJECT>/.agents/skills
cp -r .agents/skills/prompt-architect <YOUR_PROJECT>/.agents/skills/
```

### 方式 3：全局安装（本地所有项目可用）
```bash
# 复制到机器级通用技能目录（如 Antigravity / Gemini 配置目录）
mkdir -p ~/.gemini/config/skills
cp -r .agents/skills/prompt-architect ~/.gemini/config/skills/prompt-architect
```

---

<a id="usage-examples"></a>

## 💡 实战场景示例：模式 A vs. 模式 B

<table>
  <tr>
    <th width="50%">⚡ 模式 A：直接执行产出（Direct Execution）</th>
    <th width="50%">🧩 模式 B：交付可复用 Prompt（Prompt Delivery）</th>
  </tr>
  <tr>
    <td valign="top">
      <strong>用户指令示例</strong><br/>
      <code>“使用 prompt-architect 对这个 PR Diff 做一次按风险分级的只读安全与稳定性审查。”</code><br/><br/>
      <strong>智能体运行路径</strong><br/>
      1. 判别为 <strong>模式 A</strong>，主领域命中 <a href=".agents/skills/prompt-architect/frameworks/coding.md"><code>coding</code></a>，辅以 <a href=".agents/skills/prompt-architect/frameworks/standards/reasoning-verification.md"><code>reasoning-verification</code></a>。<br/>
      2. 自动读取仓库真实变更文件与 Diff，而非反问“请把代码贴给我”。<br/>
      3. 按严重度输出可定位到行号的风险发现、边界验证与最小修复建议，并通过五维自检门禁。
    </td>
    <td valign="top">
      <strong>用户指令示例</strong><br/>
      <code>“用 prompt-architect 为我写一条可用于 Midjourney / Flux 的科技产品 BENTO 信息图英文生图提示词模板。”</code><br/><br/>
      <strong>智能体运行路径</strong><br/>
      1. 判别为 <strong>模式 B</strong>，主领域命中 <a href=".agents/skills/prompt-architect/frameworks/image.md"><code>image</code></a>，辅以 <a href=".agents/skills/prompt-architect/frameworks/standards/prompt-frameworks.md"><code>prompt-frameworks</code></a>。<br/>
      2. 按需查阅 <code>examples/image/</code> 的 Bento Grid 案例结构，补充画幅、材质与留白约束。<br/>
      3. 输出带清晰 <code>{{variables}}</code> 占位符与缺失项标注的自包含英文 Prompt 代码块，<strong>绝不越权执行下游任务</strong>。
    </td>
  </tr>
</table>

---

<a id="domain-frameworks"></a>

## 🧭 16 大领域框架全景导航

保留全部 **16 个分类**与 **186 条精选案例**，围绕四大能力支柱精准覆盖研发、思考、内容与创意全场景：

<div align="center">
  <img src="assets/four-pillars.png" alt="Prompt-Architect Four Macro Pillars" width="94%" />
</div>

### 1. 研发工程与智能体（Engineering & Agents · 45 条案例）

| 分类目录 | 中文名称 | 核心骨架要点 | 提炼框架 | 精选案例 |
| :--- | :--- | :--- | :---: | :---: |
| `coding` | 编程开发与运维 | Discover→ADR→TDD 闭环 · 三步排错自迭代 · 风险分级只读审查 | [coding.md](.agents/skills/prompt-architect/frameworks/coding.md) | [20 条](.agents/skills/prompt-architect/examples/coding/INDEX.md) |
| `cursor-rules` | 编码规范 (Cursor Rules) | Glob 作用域 · WHY-Oriented 规范 · 版本防坑与反过度工程 | [cursor-rules.md](.agents/skills/prompt-architect/frameworks/cursor-rules.md) | [14 条](.agents/skills/prompt-architect/examples/cursor-rules/INDEX.md) |
| `agent` | 单 Agent 与系统提示 | 触发受理 → 权限边界 → 异常处理 → 实测验收与人工交接闭环 | [agent.md](.agents/skills/prompt-architect/frameworks/agent.md) | [8 条](.agents/skills/prompt-architect/examples/agent/INDEX.md) |
| `multi-agent` | 多 Agent 协作 | CPIR 四角色职责与写入隔离 · 交接契约 · 2 轮收敛升级机制 | [multi-agent.md](.agents/skills/prompt-architect/frameworks/multi-agent.md) | [3 条](.agents/skills/prompt-architect/examples/multi-agent/INDEX.md) |

### 2. 深度思考、研究与数据（Thinking, Research & Data · 45 条案例）

| 分类目录 | 中文名称 | 核心骨架要点 | 提炼框架 | 精选案例 |
| :--- | :--- | :--- | :---: | :---: |
| `thinking` | 深度思考与决策分析 | 论断证据审计与谬误扫描 · 红队压力推演 · DSRP 系统思考 | [thinking.md](.agents/skills/prompt-architect/frameworks/thinking.md) | [12 条](.agents/skills/prompt-architect/examples/thinking/INDEX.md) |
| `research` | 调研与学术研究 | 循证对比四层证据分离 · 可追溯引文 · 学位论文先做后写流水线 | [research.md](.agents/skills/prompt-architect/frameworks/research.md) | [12 条](.agents/skills/prompt-architect/examples/research/INDEX.md) |
| `data-analysis` | 数据分析与图表可视化 | 分子分母口径与质量校验 · 描述 vs 因果边界 · 图表源码严格契约 | [data-analysis.md](.agents/skills/prompt-architect/frameworks/data-analysis.md) | [11 条](.agents/skills/prompt-architect/examples/data-analysis/INDEX.md) |
| `extraction` | 信息提取与总结 | Fabric 高密度分节提炼 · 会议/Diff/论文摘要 · 低幻觉 Schema 抽取 | [extraction.md](.agents/skills/prompt-architect/frameworks/extraction.md) | [10 条](.agents/skills/prompt-architect/examples/extraction/INDEX.md) |

### 3. 写作、产品与增长（Writing, Product & Growth · 54 条案例）

| 分类目录 | 中文名称 | 核心骨架要点 | 提炼框架 | 精选案例 |
| :--- | :--- | :--- | :---: | :---: |
| `writing` | 写作与文本改写 | CO-STAR 写作 · 事实保真缺项标注 · 三步范文风格逆向提取 | [writing.md](.agents/skills/prompt-architect/frameworks/writing.md) | [14 条](.agents/skills/prompt-architect/examples/writing/INDEX.md) |
| `product` | 产品管理与效率办公 | 需求拆解与验收标准 · PRD/User Story · STAR 简历与会议纪要 | [product.md](.agents/skills/prompt-architect/frameworks/product.md) | [15 条](.agents/skills/prompt-architect/examples/product/INDEX.md) |
| `marketing` | 营销与内容运营 | 卖点利益转化 · 平台原生爆款钩子 · GEO 生成式引擎引用优化 | [marketing.md](.agents/skills/prompt-architect/frameworks/marketing.md) | [11 条](.agents/skills/prompt-architect/examples/marketing/INDEX.md) |
| `learning` | 学习辅导与双语翻译 | 费曼直觉精讲 · 苏格拉底单步追问 · 康奈尔/SQ3R 与闪卡测验 | [learning.md](.agents/skills/prompt-architect/frameworks/learning.md) | [14 条](.agents/skills/prompt-architect/examples/learning/INDEX.md) |

### 4. 元提示、视觉影音与生活（Meta, Multimedia & Lifestyle · 42 条案例）

| 分类目录 | 中文名称 | 核心骨架要点 | 提炼框架 | 精选案例 |
| :--- | :--- | :--- | :---: | :---: |
| `meta-prompt` | 元提示词与提示工程 | 五步诊断重构 · 文章/图片逆向反编译 · 多模型风格适配与 Skill 互转 | [meta-prompt.md](.agents/skills/prompt-architect/frameworks/meta-prompt.md) | [13 条](.agents/skills/prompt-architect/examples/meta-prompt/INDEX.md) |
| `image` | 图像与视觉设计 | 六要素自然语言生图公式 · 参考特征保留 · 信息图/Draw.io 商业视觉 | [image.md](.agents/skills/prompt-architect/frameworks/image.md) | [12 条](.agents/skills/prompt-architect/examples/image/INDEX.md) |
| `video` | 视频与分镜脚本 | 全局视觉锚点 · 严格相加镜头时间轴 · I2V 与 3 秒钩子口播 | [video.md](.agents/skills/prompt-architect/frameworks/video.md) | [9 条](.agents/skills/prompt-architect/examples/video/INDEX.md) |
| `lifestyle` | 生活服务、健康与创意娱乐 | 个人约束先行采集 · 多线并行生活排程 · 专业边界免责声明 | [lifestyle.md](.agents/skills/prompt-architect/frameworks/lifestyle.md) | [8 条](.agents/skills/prompt-architect/examples/lifestyle/INDEX.md) |

> 查看统一总索引：[frameworks/INDEX.md](.agents/skills/prompt-architect/frameworks/INDEX.md) · [examples/INDEX.md](.agents/skills/prompt-architect/examples/INDEX.md)

---

<a id="engineering-standards"></a>

## 📐 6 份跨领域工程规范（Engineering Standards）

<table>
  <tr>
    <td width="33.3%" valign="top">
      <h4>1. <a href=".agents/skills/prompt-architect/frameworks/standards/prompt-frameworks.md">经典提示词框架选型</a></h4>
      <code>prompt-frameworks.md</code><br/><br/>
      <strong>核心内容</strong>：CO-STAR / RTF / RISEN / CRISPE / LangGPT / Fabric / Anthropic XML 对比与标准骨架。<br/>
      <strong>何时加载</strong>：从零构造、重构或对比提示词结构时。
    </td>
    <td width="33.3%" valign="top">
      <h4>2. <a href=".agents/skills/prompt-architect/frameworks/standards/agent-context-engineering.md">强智能体上下文工程</a></h4>
      <code>agent-context-engineering.md</code><br/><br/>
      <strong>核心内容</strong>：先读后改、渐进披露、编辑范围边界与聊天式提示词向工具动作的升级规范。<br/>
      <strong>何时加载</strong>：读写代码、跑命令或多步工具协作任务。
    </td>
    <td width="33.3%" valign="top">
      <h4>3. <a href=".agents/skills/prompt-architect/frameworks/standards/reasoning-verification.md">推理与防幻觉验证</a></h4>
      <code>reasoning-verification.md</code><br/><br/>
      <strong>核心内容</strong>：CoT / ToT / ReAct / Red-Teaming / DSRP 与四层证据分离、禁止编造引文铁律。<br/>
      <strong>何时加载</strong>：复杂架构决策、深度调研与逻辑审计时。
    </td>
  </tr>
  <tr>
    <td width="33.3%" valign="top">
      <h4>4. <a href=".agents/skills/prompt-architect/frameworks/standards/structured-output-spec.md">结构化输出契约</a></h4>
      <code>structured-output-spec.md</code><br/><br/>
      <strong>核心内容</strong>：JSON / YAML Schema、表格卫生、Mermaid / Draw.io XML / Excalidraw 与审查报告契约。<br/>
      <strong>何时加载</strong>：需要严格机器解析、画图或标准化交付物时。
    </td>
    <td width="33.3%" valign="top">
      <h4>5. <a href=".agents/skills/prompt-architect/frameworks/standards/eval-rubric-checklist.md">交付前五维自检门禁</a></h4>
      <code>eval-rubric-checklist.md</code><br/><br/>
      <strong>核心内容</strong>：目标对齐、事实保真、约束自洽、去冗余、可验证性五维快速核对评分卡。<br/>
      <strong>何时加载</strong>：复杂任务或定制 Prompt 输出前 10 秒自检。
    </td>
    <td width="33.3%" valign="top">
      <h4>6. <a href=".agents/skills/prompt-architect/frameworks/standards/skill-and-rules-authoring.md">Skill 与规则编写规范</a></h4>
      <code>skill-and-rules-authoring.md</code><br/><br/>
      <strong>核心内容</strong>：<code>SKILL.md</code>、<code>AGENTS.md</code>、<code>.cursorrules</code> / <code>.mdc</code> 编写规范及 Prompt↔Skill 互转。<br/>
      <strong>何时加载</strong>：沉淀团队工作流、创建新 Skill 或规范文件时。
    </td>
  </tr>
</table>

---

<a id="structure"></a>

## 🗂️ 目录结构与扩展沉淀

```text
Prompt-Architect/
├── assets/                                     # 仓库视觉展示资产（1280×720 高清图表）
├── README.md                                   # 中文展示主页
├── README_EN.md                                # 英文展示主页 (English Showcase)
├── LICENSE                                     # Apache-2.0 开源协议
└── .agents/skills/prompt-architect/
    ├── SKILL.md                                # 总控 Skill：四步闭环 + 16 类路由 + 6 份规范入口
    ├── frameworks/
    │   ├── INDEX.md                            # 单页框架与规范总导航
    │   ├── standards/                          # 6 份跨领域经典框架与强智能体规范
    │   └── <category>.md                       # 16 份领域提炼执行框架
    ├── examples/
    │   ├── INDEX.md                            # 精选案例总索引（186 条）
    │   ├── _TEMPLATE.md                        # 标准化案例卡片模板
    │   └── <category>/                         # 16 类精选原版案例（含各自 INDEX.md）
    └── references/                             # V1 原始 8 类编写参考指南
```

- **补充新案例**：按 [`examples/_TEMPLATE.md`](.agents/skills/prompt-architect/examples/_TEMPLATE.md) 格式存入 `examples/<category>/<slug>.md`，并同步更新对应分类的 `INDEX.md` 与 [`examples/INDEX.md`](.agents/skills/prompt-architect/examples/INDEX.md)。
- **提炼新规则**：若某类反复出现高价值方法论或新反模式，直接沉淀回对应的 [`frameworks/<category>.md`](.agents/skills/prompt-architect/frameworks/INDEX.md)；设计跨领域通用模板时，可按需参考 [`references/`](.agents/skills/prompt-architect/references/writing.md) 下的原始领域指南。

---

<a id="credits"></a>

## 🙏 精选案例来源与开源协议

全部案例均源自以下核验过许可协议的开源项目与官方工程指南（共 **186** 条精选原版案例），在此向各上游作者与开源社区致谢：

<details>
<summary><strong>点击展开全部 13 个核验来源与开源协议明细（共 186 条）</strong></summary>

<br/>

| 来源仓库 / 官方指南 | 精选条数 | 开源协议 |
| :--- | ---: | :---: |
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

</details>

<br/>

<div align="center">

本项目基于 <a href="LICENSE"><strong>Apache License 2.0</strong></a> 开源发布 · 原版精选案例保留其各自的原始开源协议与完整署名

<br/>

<a href="#top">⬆ 返回顶部</a>

</div>
