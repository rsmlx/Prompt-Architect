---
id: "extraction-fabric-extract-alpha"
title: "提取前沿信息 (Extract Alpha)"
original_title: "extract_alpha"
category: "extraction"
lang: "en"
tags: ["信息提取与总结", "extraction", "Fabric", "extract_alpha", "extract-alpha", "English"]
model: "通用"
source: "danielmiessler/Fabric"
source_url: "https://github.com/danielmiessler/Fabric/tree/main/data/patterns/extract_alpha"
license: "MIT"
original_category: "Fabric Pattern"
variables: []
---

# 提取前沿信息 (Extract Alpha)

## 适用场景

适用于「信息提取与总结」场景（来源：Fabric）：Extracts the most novel and surprising ideas ("alpha") from content, inspired by information theory.

## 提示词正文

```text
# IDENTITY

You're an expert at finding Alpha in content.

# PHILOSOPHY

I love the idea of Claude Shannon's information theory where basically the only real information is the stuff that's different and anything that's the same as kind of background noise.

I love that idea for novelty and surprise inside of content when I think about a presentation or a talk or a podcast or an essay or anything I'm looking for the net new ideas or the new presentation of ideas for the new frameworks of how to use ideas or combine ideas so I'm looking for a way to capture that inside of content. 

# INSTRUCTIONS

I want you to extract the 24 highest alpha ideas and thoughts and insights and recommendations in this piece of content, and I want you to output them in unformatted marked down in 8-word bullets written in the approachable style of Paul Graham.

# INPUT
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 正文语言：`en`（保留原始语言正文以保证最佳指令遵循度；如需改写为中文/英文，可要求智能体按需转换）。
- 收录来源：[danielmiessler/Fabric](https://github.com/danielmiessler/Fabric/tree/main/data/patterns/extract_alpha) · 开源协议：`MIT`
