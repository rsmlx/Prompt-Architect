---
id: "image-pc-product-image-highlight-extraction"
title: "生图 · Product Image Highlight Extraction"
original_title: "Product Image Highlight Extraction"
category: "image"
lang: "en"
tags: ["图像与视觉生成", "image", "prompts.chat", "structured", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "STRUCTURED"
variables: []
---

# 生图 · Product Image Highlight Extraction

## 适用场景

适用于「图像与视觉生成」场景（来源：prompts.chat）："role": "Product Image Analyst",

## 提示词正文

```text
{
  "role": "Product Image Analyst",
  "task": "Analyze product images to extract key selling points.",
  "instructions": "Using the provided product image, identify and outline the main selling points that make the product attractive to potential buyers.",
  "constraints": [
    "Focus on visual elements such as design, color, and unique features.",
    "Consider the target audience's preferences and interests.",
    "Highlight any distinguishing factors that set the product apart from competitors."
  ],
  "output_format": "List of key selling points with brief descriptions."
}
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 正文语言：`en`（保留原始语言正文以保证最佳指令遵循度；如需改写为中文/英文，可要求智能体按需转换）。
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
