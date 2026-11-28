---
id: "thinking-openai-stepwise-reasoning-grounded-verification"
title: "OpenAI 指南 · 逐步推理与自我校验 (Reference Check)"
original_title: "OpenAI Stepwise Reasoning & Grounded Verification"
category: "thinking"
subcategory: "战略规划与深度决策"
lang: "en"
tags: ["深度思考与决策分析", "thinking", "战略规划与深度决策", "官方指南", "Official", "OpenAI", "OpenAI Stepwise Reasoning & Grounded Verification", "English"]
model: "通用"
source: "OpenAI Prompt Engineering Guide"
source_url: "https://platform.openai.com/docs/guides/prompt-engineering"
license: "官方文档"
original_category: "Official Pattern"
variables:
  - name: "reference_text"
    desc: "输入或替换 `reference_text`"
    required: true
  - name: "question"
    desc: "输入或替换 `question`"
    required: true
---

# OpenAI 指南 · 逐步推理与自我校验 (Reference Check)

## 适用场景

要求模型仅基于给定参考资料作答，逐步核验每条结论的出处与充分性，降低幻觉。

## 提示词正文

```text
Use the provided reference text delimited by <articles> tags to answer the question below.
First, locate verbatim quotes from <articles> that directly support answering the question.
Second, synthesize a clear answer grounded strictly in those quotes.
If the reference text does not contain enough information to answer, reply exactly with: "I could not find an answer in the provided references."

<articles>
{{reference_text}}
</articles>

Question: {{question}}
```

## 使用说明

- 关键变量/占位符：`{{reference_text}}`、`{{question}}`
- 所属分类：`thinking` / 战略规划与深度决策 · 正文语言：`en`
- 收录来源：[OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering) · 开源协议：`官方文档`
