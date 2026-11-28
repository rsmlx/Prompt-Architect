---
id: "meta-prompt-peg-zero-shot-prompting"
title: "提示工程范式 · Zero-Shot Prompting"
original_title: "Zero-Shot Prompting"
category: "meta-prompt"
lang: "en"
tags: ["元提示词与工程", "meta-prompt", "Prompt Engineering", "提示词工程", "Zero-Shot Prompting", "English"]
model: "通用"
source: "dair-ai/Prompt-Engineering-Guide"
source_url: "https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-advanced-usage.md"
license: "MIT"
original_category: "prompts-advanced-usage"
variables: []
---

# 提示工程范式 · Zero-Shot Prompting

## 适用场景

适用于「元提示词与工程」场景（来源：Prompt-Engineering-Guide）：LLMs today trained on large amounts of data and tuned to follow instructions, are capable of performing tasks zero-shot. We tried a few zero-shot examples in...

## 提示词正文

```text
Classify the text into neutral, negative, or positive. 

Text: I think the vacation is okay.
Sentiment:
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 正文语言：`en`（保留原始语言正文以保证最佳指令遵循度；如需改写为中文/英文，可要求智能体按需转换）。
- 收录来源：[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-advanced-usage.md) · 开源协议：`MIT`
