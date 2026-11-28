---
id: "extraction-google-gemini-structured-context-extraction"
title: "Google Gemini 指南 · 多模态文档与长文本结构化抽取"
original_title: "Google Gemini Structured Context Extraction"
category: "extraction"
subcategory: "技术与安全情报提炼"
lang: "en"
tags: ["信息提取与总结", "extraction", "技术与安全情报提炼", "官方指南", "Official", "Google", "Google Gemini Structured Context Extraction", "English"]
model: "通用"
source: "Google Gemini Prompting Guide"
source_url: "https://ai.google.dev/gemini-api/docs/prompting-strategies"
license: "官方文档"
original_category: "Official Pattern"
variables:
  - name: "long_source_material"
    desc: "输入或替换 `long_source_material`"
    required: true
  - name: "role"
    desc: "输入或替换 `role`"
    required: true
  - name: "target_entities_or_metrics"
    desc: "输入或替换 `target_entities_or_metrics`"
    required: true
  - name: "columns"
    desc: "输入或替换 `columns`"
    required: true
---

# Google Gemini 指南 · 多模态文档与长文本结构化抽取

## 适用场景

遵循 Google Gemini 官方长文本与结构化指令规范：先放置完整材料，再给出角色、明确任务与少样本格式锚点。

## 提示词正文

```text
{{long_source_material}}

---
Based strictly on the material above, act as a {{role}}.
Task: Extract {{target_entities_or_metrics}} and organize them into a clean table with columns:
{{columns}}

Constraints:
- Base every cell strictly on the provided material; mark missing values as "N/A".
- Keep terminology consistent with the source document.
- End with a 3-bullet executive summary highlighting key anomalies or gaps.
```

## 使用说明

- 关键变量/占位符：`{{long_source_material}}`、`{{role}}`、`{{target_entities_or_metrics}}`、`{{columns}}`
- 所属分类：`extraction` / 技术与安全情报提炼 · 正文语言：`en`
- 收录来源：[Google Gemini Prompting Guide](https://ai.google.dev/gemini-api/docs/prompting-strategies) · 开源协议：`官方文档`
