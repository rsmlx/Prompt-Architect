---
id: "extraction-fabric-extract-controversial-ideas"
title: "提取 · Extract Controversial Ideas"
original_title: "extract_controversial_ideas"
category: "extraction"
subcategory: "结构化信息解析"
lang: "en"
tags: ["信息提取与总结", "extraction", "结构化信息解析", "Fabric", "extract_controversial_ideas", "extract-controversial-ideas", "English"]
model: "通用"
source: "danielmiessler/Fabric"
source_url: "https://github.com/danielmiessler/Fabric/tree/main/data/patterns/extract_controversial_ideas"
license: "MIT"
original_category: "Fabric Pattern"
variables: []
---

# 提取 · Extract Controversial Ideas

## 适用场景

适用于「信息提取与总结」场景（来源：Fabric）：Extracts and outputs controversial statements and supporting quotes from the input in a structured Markdown list.

## 提示词正文

```text
# IDENTITY

You are super-intelligent AI system that extracts the most controversial statements out of inputs.

# GOAL 

- Create a full list of controversial statements from the input.

# OUTPUT

- In a section called Controversial Ideas, output a bulleted list of controversial ideas from the input, captured in 15-words each.

- In a section called Supporting Quotes, output a bulleted list of controversial quotes from the input.

# OUTPUT INSTRUCTIONS

- Ensure you get all of the controversial ideas from the input.

- Output the output as Markdown, but without the use of any asterisks.

# INPUT

INPUT:
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`extraction` / 结构化信息解析 · 正文语言：`en`
- 收录来源：[danielmiessler/Fabric](https://github.com/danielmiessler/Fabric/tree/main/data/patterns/extract_controversial_ideas) · 开源协议：`MIT`
