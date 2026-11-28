---
id: "coding-openai-delimiter-structured-json-extraction"
title: "OpenAI 指南 · 分隔符与可控结构化输出 (JSON Schema)"
original_title: "OpenAI Delimiter & Structured JSON Extraction"
category: "coding"
subcategory: "通用编程辅助"
lang: "en"
tags: ["编程开发与运维", "coding", "通用编程辅助", "官方指南", "Official", "OpenAI", "OpenAI Delimiter & Structured JSON Extraction", "English"]
model: "通用"
source: "OpenAI Prompt Engineering Guide"
source_url: "https://platform.openai.com/docs/guides/prompt-engineering"
license: "官方文档"
original_category: "Official Pattern"
variables:
  - name: "json_schema"
    desc: "输入或替换 `json_schema`"
    required: true
  - name: "source_text"
    desc: "输入或替换 `source_text`"
    required: true
---

# OpenAI 指南 · 分隔符与可控结构化输出 (JSON Schema)

## 适用场景

参考 OpenAI 官方分隔符与确定性结构化输出规范，将非结构化文本精准解析为固定 JSON。

## 提示词正文

```text
You will be provided with text delimited by triple quotes.
Extract the structured fields matching the schema below and return ONLY valid JSON with no markdown commentary.

Target Schema:
{{json_schema}}

Rules:
- Use null for any field not explicitly supported by the source text.
- Preserve original numbers, dates, and identifiers verbatim.
- Do not infer or fabricate unstated attributes.

"""
{{source_text}}
"""
```

## 使用说明

- 关键变量/占位符：`{{json_schema}}`、`{{source_text}}`
- 所属分类：`coding` / 通用编程辅助 · 正文语言：`en`
- 收录来源：[OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering) · 开源协议：`官方文档`
