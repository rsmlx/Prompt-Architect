---
id: "meta-prompt-peg-specificity"
title: "提示工程范式 · Specificity"
original_title: "Specificity"
category: "meta-prompt"
subcategory: "官方指南与经典范式"
lang: "en"
tags: ["元提示词与提示工程", "meta-prompt", "官方指南与经典范式", "Prompt Engineering", "提示词工程", "Specificity", "English"]
model: "通用"
source: "dair-ai/Prompt-Engineering-Guide"
source_url: "https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-intro.md"
license: "MIT"
original_category: "prompts-intro"
variables: []
---

# 提示工程范式 · Specificity

## 适用场景

适用于「元提示词与提示工程」场景（来源：Prompt-Engineering-Guide）：Be very specific about the instruction and task you want the model to perform. The more descriptive and detailed the prompt is, the better the results. This...

## 提示词正文

```text
Extract the name of places in the following text. 

Desired format:
Place: <comma_separated_list_of_places>

Input: "Although these developments are encouraging to researchers, much is still a mystery. “We often have a black box between the brain and the effect we see in the periphery,” says Henrique Veiga-Fernandes, a neuroimmunologist at the Champalimaud Centre for the Unknown in Lisbon. “If we want to use it in the therapeutic context, we need to understand the mechanism."
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`meta-prompt` / 官方指南与经典范式 · 正文语言：`en`
- 收录来源：[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-intro.md) · 开源协议：`MIT`
