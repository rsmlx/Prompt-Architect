---
id: "meta-prompt-peg-single-turn-tasks"
title: "提示工程范式 · Single-turn tasks"
original_title: "Single-turn tasks"
category: "meta-prompt"
subcategory: "官方指南与经典范式"
lang: "en"
tags: ["元提示词与提示工程", "meta-prompt", "官方指南与经典范式", "Prompt Engineering", "提示词工程", "Single-turn tasks", "English"]
model: "通用"
source: "dair-ai/Prompt-Engineering-Guide"
source_url: "https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-chatgpt.md"
license: "MIT"
original_category: "prompts-chatgpt"
variables: []
---

# 提示工程范式 · Single-turn tasks

## 适用场景

适用于「元提示词与提示工程」场景（来源：Prompt-Engineering-Guide）：The chat format enables multi-turn conversations but it also supports single-turn tasks similar to what we used with `text-davinci-003`. This means we can us...

## 提示词正文

```text
USER: Answer the question based on the context below. Keep the answer short and concise. Respond "Unsure about answer" if not sure about the answer.

Context: Teplizumab traces its roots to a New Jersey drug company called Ortho Pharmaceutical. There, scientists generated an early version of the antibody, dubbed OKT3. Originally sourced from mice, the molecule was able to bind to the surface of T cells and limit their cell-killing potential. In 1986, it was approved to help prevent organ rejection after kidney transplants, making it the first therapeutic antibody allowed for human use.

Question: What was OKT3 originally sourced from?

Answer:
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`meta-prompt` / 官方指南与经典范式 · 正文语言：`en`
- 收录来源：[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-chatgpt.md) · 开源协议：`MIT`
