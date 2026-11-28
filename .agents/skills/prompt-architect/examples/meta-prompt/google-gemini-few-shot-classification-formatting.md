---
id: "meta-prompt-google-gemini-few-shot-classification-formatting"
title: "Google Gemini 指南 · Few-Shot 少样本风格与格式对齐"
original_title: "Google Gemini Few-Shot Classification & Formatting"
category: "meta-prompt"
subcategory: "官方指南与经典范式"
lang: "en"
tags: ["元提示词与提示工程", "meta-prompt", "官方指南与经典范式", "官方指南", "Official", "Google", "Google Gemini Few-Shot Classification & Formatting", "English"]
model: "通用"
source: "Google Gemini Prompting Guide"
source_url: "https://ai.google.dev/gemini-api/docs/prompting-strategies"
license: "官方文档"
original_category: "Official Pattern"
variables:
  - name: "allowed_labels"
    desc: "输入或替换 `allowed_labels`"
    required: true
  - name: "example_input_1"
    desc: "输入或替换 `example_input_1`"
    required: true
  - name: "example_label_1"
    desc: "输入或替换 `example_label_1`"
    required: true
  - name: "example_reason_1"
    desc: "输入或替换 `example_reason_1`"
    required: true
  - name: "example_input_2"
    desc: "输入或替换 `example_input_2`"
    required: true
  - name: "example_label_2"
    desc: "输入或替换 `example_label_2`"
    required: true
  - name: "example_reason_2"
    desc: "输入或替换 `example_reason_2`"
    required: true
  - name: "user_input"
    desc: "输入或替换 `user_input`"
    required: true
---

# Google Gemini 指南 · Few-Shot 少样本风格与格式对齐

## 适用场景

使用 2–3 组清晰一致的输入输出示例（Few-Shot）稳定分类、改写或格式转换任务的输出格式。

## 提示词正文

```text
Classify each input into one of the allowed labels ({{allowed_labels}}) and provide a one-line rationale matching the exact format below.

Example 1:
Input: {{example_input_1}}
Label: {{example_label_1}}
Reason: {{example_reason_1}}

Example 2:
Input: {{example_input_2}}
Label: {{example_label_2}}
Reason: {{example_reason_2}}

Now classify:
Input: {{user_input}}
Label:
```

## 使用说明

- 关键变量/占位符：`{{allowed_labels}}`、`{{example_input_1}}`、`{{example_label_1}}`、`{{example_reason_1}}`、`{{example_input_2}}`、`{{example_label_2}}`、`{{example_reason_2}}`、`{{user_input}}`
- 所属分类：`meta-prompt` / 官方指南与经典范式 · 正文语言：`en`
- 收录来源：[Google Gemini Prompting Guide](https://ai.google.dev/gemini-api/docs/prompting-strategies) · 开源协议：`官方文档`
