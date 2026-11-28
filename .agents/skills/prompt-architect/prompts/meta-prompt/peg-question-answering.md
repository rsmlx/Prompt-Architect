---
id: "meta-prompt-peg-question-answering"
title: "提示工程范式 · Question Answering"
original_title: "Question Answering"
category: "meta-prompt"
subcategory: "官方指南与经典范式"
lang: "en"
tags: ["元提示词与提示工程", "meta-prompt", "官方指南与经典范式", "Prompt Engineering", "提示词工程", "Question Answering", "English"]
model: "通用"
source: "dair-ai/Prompt-Engineering-Guide"
source_url: "https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-basic-usage.md"
license: "MIT"
original_category: "prompts-basic-usage"
variables: []
---

# 提示工程范式 · Question Answering

## 适用场景

适用于「元提示词与提示工程」场景（来源：Prompt-Engineering-Guide）：One of the best ways to get the model to respond to specific answers is to improve the format of the prompt. As covered before, a prompt could combine instru...

## 提示词正文

```text
Answer the question based on the context below. Keep the answer short. Respond "Unsure about answer" if not sure about the answer.

Context: Teplizumab traces its roots to a New Jersey drug company called Ortho Pharmaceutical. There, scientists generated an early version of the antibody, dubbed OKT3. Originally sourced from mice, the molecule was able to bind to the surface of T cells and limit their cell-killing potential. In 1986, it was approved to help prevent organ rejection after kidney transplants, making it the first therapeutic antibody allowed for human use.

Question: What was OKT3 originally sourced from?

Answer:
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`meta-prompt` / 官方指南与经典范式 · 正文语言：`en`
- 收录来源：[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-basic-usage.md) · 开源协议：`MIT`
