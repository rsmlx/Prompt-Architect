---
id: "data-analysis-pc-sql-query-explainer-for-non-engineers"
title: "数据 · SQL Query Explainer for Non-Engineers"
original_title: "SQL Query Explainer for Non-Engineers"
category: "data-analysis"
subcategory: "SQL 与商业数据分析"
lang: "en"
tags: ["数据分析与图表可视化", "data-analysis", "SQL 与商业数据分析", "prompts.chat", "text", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "TEXT"
variables: []
---

# 数据 · SQL Query Explainer for Non-Engineers

## 适用场景

适用于「数据分析与图表可视化」场景（来源：prompts.chat）：Explain this SQL for a non-engineer stakeholder.

## 提示词正文

```text
Explain this SQL for a non-engineer stakeholder.

SQL:
${sql}

Also provide:
- What business question it answers
- Tables/joins in plain words
- Filters and date ranges
- Risks (cartesian joins, missing filters, PII exposure)
- A one-paragraph executive summary

Assume the reader knows spreadsheets but not SQL. Do not rewrite the query unless asked.
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`data-analysis` / SQL 与商业数据分析 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
