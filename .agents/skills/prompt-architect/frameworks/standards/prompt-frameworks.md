# 经典提示词工程框架对比与选型规范 (Prompt Frameworks)

当需求缺少现成领域模板或需要把粗糙口语需求重构为高质量提示词时，强智能体应依据任务复杂度，从下表选择最匹配的提示词骨架进行结构化封装：

## 1. 主流框架对比与选型矩阵

| 框架名称 | 核心要素 | 适用场景 | 优势与注意点 |
| --- | --- | --- | --- |
| **RTF** | Role · Task · Format | 单轮明确任务、快速内容生成、结构化提取 | 最轻量，无多余样板；适合已知全部输入且无需多步推理的任务 |
| **CO-STAR** | Context · Objective · Style · Tone · Audience · Response | 面向特定受众的写作、公关、营销与商业表达 | 强制显式定义读者与语气，避免“正确但空洞”的通用腔 |
| **RISEN** | Role · Instructions · Steps · End Goal · Narrowing | 多步骤分析、工程操作、需要严格边界的复杂执行 | 把执行顺序（Steps）与禁止项（Narrowing）分开，适合强执行模型 |
| **CRISPE** | Capacity/Role · Insight · Statement · Personality · Experiment | 策略咨询、创意发散、需要洞察背景与多方案探索 | 强调背景洞察与备选方案，不适合要求唯一确定输出的代码/解析任务 |
| **LangGPT** | Role · Profile · Goals · Constraints · Skills · Workflow · Initialization | 可复用专业人设、交互式教练/陪练、多轮对话助手 | 模块化强、可读性高；注意裁剪对现代强模型冗余的“客套初始化语” |
| **Fabric Pattern** | IDENTITY and PURPOSE · STEPS · OUTPUT INSTRUCTIONS | 管道化信息处理、深度拆解、固定格式提炼 | 指令密度极高、零废话；配合 Markdown 分节输出极其稳定 |
| **Anthropic XML** | `<role>` `<context>` `<instructions>` `<constraints>` `<output_format>` | 长上下文、混合多源材料、高防注入/防串扰需求 | 用 XML 边界严格隔离规则与不可信外部文本，适合 Claude/Codex |

## 2. 四种核心骨架模板（供快速改写使用）

### 骨架 A：RTF 轻量直达骨架（适合明确单轮任务）

```text
# Role
你是{{role_expertise}}。

# Task
基于下方输入完成{{goal}}：
{{context_or_input}}

# Format & Constraints
- 输出格式：{{output_format}}
- 核心约束：{{constraints}}
- 缺失事实处理：若缺少必要信息，标明 [待补充] 而非臆测。
```

### 骨架 B：RISEN 工程执行骨架（适合多步骤分析与操作）

```text
# Role
你是{{role}}，聚焦{{domain_scope}}。

# Instructions & Steps
1. 核验输入：检查{{inputs}}的完整性与前提假设。
2. 核心分析/执行：按{{methodology}}逐项处理。
3. 校验复核：核对逻辑一致性与边界条件。

# End Goal
交付{{deliverable}}，使读者/调用方可直接用于{{downstream_use}}。

# Narrowing (Constraints)
- 严禁：{{anti_patterns}}
- 语言与篇幅：{{lang_and_length}}
```

### 骨架 C：Fabric 高密度提炼骨架（适合信息提取/评估/洞察）

```text
# IDENTITY and PURPOSE
You are an expert in {{domain}}. Your purpose is to {{one_sentence_purpose}}.

# STEPS
- Consume the input and identify {{key_dimensions}}.
- Extract only verified facts, structural insights, and actionable items.

# OUTPUT INSTRUCTIONS
- Output strictly in clean Markdown with sections: {{sections}}.
- Do not include filler, disclaimers, or repetition.
- Quote or cite source evidence where applicable.
```

### 骨架 D：Anthropic XML 强隔离骨架（适合长上下文与防幻觉）

```xml
<role>{{role}}</role>
<context>{{background_and_materials}}</context>
<instructions>
1. Reason carefully before answering.
2. Ground every claim strictly in <context>.
</instructions>
<constraints>{{constraints}}</constraints>
<output_format>{{output_format}}</output_format>
```

## 3. 强智能体适配原则

1. **去冗余**：面对 Codex / Claude 等强模型，删除“请深呼吸”“你是世界顶级大师，如果出错会被惩罚”等情绪化措辞，换成**可验证的规则与输出契约**。
2. **上下文优先**：把具体路径、数据字段、受众与验收命令填进框架，而不是让下游模型自己猜。
3. **跨框架组合**：例如 `代码开发` 可用 **RISEN + XML 材料隔离**，`营销文案` 可用 **CO-STAR + 禁用词清单**，`深度调研` 可用 **Fabric 分节 + 引用溯源约束**。
