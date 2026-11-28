---
id: "meta-prompt-peg-generating-data"
title: "提示工程范式 · Generating Data"
original_title: "Generating Data"
category: "meta-prompt"
subcategory: "官方指南与经典范式"
lang: "en"
tags: ["元提示词与提示工程", "meta-prompt", "官方指南与经典范式", "Prompt Engineering", "提示词工程", "Generating Data", "English"]
model: "通用"
source: "dair-ai/Prompt-Engineering-Guide"
source_url: "https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-applications.md"
license: "MIT"
original_category: "prompts-applications"
variables: []
---

# 提示工程范式 · Generating Data

## 适用场景

适用于「元提示词与提示工程」场景（来源：Prompt-Engineering-Guide）：LLMs have strong capabilities to generate text. Using effective prompt strategies can steer the model to produce better, more consistent, and more factual re...

## 提示词正文

```text
Produce 10 exemplars for sentiment analysis. Examples are categorized as either positive or negative. Produce 2 negative examples and 8 positive examples. Use this format for the examples:
Q: <sentence>
A: <sentiment>
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`meta-prompt` / 官方指南与经典范式 · 正文语言：`en`
- 收录来源：[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-applications.md) · 开源协议：`MIT`
