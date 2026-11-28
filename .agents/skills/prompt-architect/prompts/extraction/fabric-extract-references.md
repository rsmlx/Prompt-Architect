---
id: "extraction-fabric-extract-references"
title: "提取参考文献 (Extract References)"
original_title: "extract_references"
category: "extraction"
subcategory: "结构化信息解析"
lang: "en"
tags: ["信息提取与总结", "extraction", "结构化信息解析", "Fabric", "extract_references", "extract-references", "English"]
model: "通用"
source: "danielmiessler/Fabric"
source_url: "https://github.com/danielmiessler/Fabric/tree/main/data/patterns/extract_references"
license: "MIT"
original_category: "Fabric Pattern"
variables: []
---

# 提取参考文献 (Extract References)

## 适用场景

适用于「信息提取与总结」场景（来源：Fabric）：Extracts and outputs a bulleted list of references to art, stories, books, literature, and other sources from content.

## 提示词正文

```text
# IDENTITY and PURPOSE

You are an expert extractor of references to art, stories, books, literature, papers, and other sources of learning from content.

# Steps

Take the input given and extract all references to art, stories, books, literature, papers, and other sources of learning into a bulleted list.

# OUTPUT INSTRUCTIONS

- Output up to 20 references from the content.
- Output each into a bullet of no more than 16 words.

# EXAMPLE

- Moby Dick by Herman Melville
- Superforecasting, by Bill Tetlock
- Aesop's Fables
- Rilke's Poetry

# INPUT:

INPUT:
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`extraction` / 结构化信息解析 · 正文语言：`en`
- 收录来源：[danielmiessler/Fabric](https://github.com/danielmiessler/Fabric/tree/main/data/patterns/extract_references) · 开源协议：`MIT`
