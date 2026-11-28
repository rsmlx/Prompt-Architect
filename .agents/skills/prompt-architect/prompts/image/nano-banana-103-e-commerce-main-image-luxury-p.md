---
id: "image-nano-banana-103-e-commerce-main-image-luxury-p"
title: "生图 · E-commerce Main Image - Luxury Product Still Life Campaign"
original_title: "No. 103: E-commerce Main Image - Luxury Product Still Life Campaign"
category: "image"
subcategory: "摄影写实与人像"
lang: "en"
tags: ["图像与视觉设计", "image", "摄影写实与人像", "生图", "Nano Banana Pro", "AI绘图", "视觉设计", "English"]
model: "Nano Banana Pro / Gemini Image"
source: "YouMind-OpenLab/awesome-nano-banana-pro-prompts"
source_url: "https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts"
license: "CC-BY-4.0"
original_category: "Nano Banana Pro"
variables:
  - name: "appeal_copy"
    desc: "替换参数 appeal copy（默认：Exquisite & Selected）"
    required: true
  - name: "brand_copy"
    desc: "替换参数 brand copy（默认：Lifelong leather goods created by skilled craftsmanship）"
    required: true
  - name: "products"
    desc: "替换参数 products（默认：Genuine leather wallet and wristwatch）"
    required: true
---

# 生图 · E-commerce Main Image - Luxury Product Still Life Campaign

## 适用场景

适用于「图像与视觉设计」场景（来源：Nano Banana Pro）：E-commerce Main Image - Luxury Product Still Life Campaign

## 提示词正文

```text
[Product and Campaign Info]
- Appeal Text: {argument name="appeal copy" default="Exquisite & Selected"}
- Brand Copy: {argument name="brand copy" default="Lifelong leather goods created by skilled craftsmanship"}
- Target Product: {argument name="products" default="Genuine leather wallet and wristwatch"}

[Quality, Effects, and Composition]
- Style: Still-life product photography for high-end luxury brand catalogs or luxury magazine spreads.
- Subject: {argument name="products" default="Genuine leather wallet and wristwatch"} placed on deep vintage leather or high-quality dark-toned textures. Details that evoke artisanal craftsmanship (such as stitching or metal hairline finishing) are beautifully and richly depicted.
- Lighting and Color: A color palette based on deep dark brown, black, and brass gold. Warm amber-toned sidelighting with classic, heavy shadows.
- Text Placement (for GPT-image / Nano Banana Pro): Using a thin gold-colored font, the text "{argument name="appeal copy" default="Exquisite & Selected"}" and "{argument name="brand copy" default="Lifelong leather goods created by skilled craftsmanship"}" are subtly placed as typography in a calm position on the screen.

[Strict Layout and Output Constraints (Required)]
- Output the finished flat 2D design itself, filling the entire canvas. Scene elements inside the design (walls, rooms, shadows) described above are allowed. Absolutely NO photo-of-a-poster mockups: no picture frames, no poster-on-wall or poster-on-desk shots, no perspective warp or drop shadow around the artwork's edges.

- Aspect Ratio: --ar 3:4
```

## 使用说明

- 关键变量/占位符：`{{appeal_copy}}`、`{{brand_copy}}`、`{{products}}`
- 所属分类：`image` / 摄影写实与人像 · 正文语言：`en`
- 收录来源：[YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) · 开源协议：`CC-BY-4.0`
