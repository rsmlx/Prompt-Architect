---
id: "image-nano-banana-39-infographic-edu-visual-regio"
title: "生图 · Infographic / Edu Visual - Regional Cultural Atlas Poster"
original_title: "No. 39: Infographic / Edu Visual - Regional Cultural Atlas Poster"
category: "image"
subcategory: "海报信息图与商业视觉"
lang: "en"
tags: ["图像与视觉设计", "image", "海报信息图与商业视觉", "生图", "Nano Banana Pro", "AI绘图", "视觉设计", "English"]
model: "Nano Banana Pro / Gemini Image"
source: "YouMind-OpenLab/awesome-nano-banana-pro-prompts"
source_url: "https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts"
license: "CC-BY-4.0"
original_category: "Nano Banana Pro"
variables:
  - name: "category"
    desc: "替换参数 category（默认：TOPIC_CATEGORY）"
    required: true
  - name: "region"
    desc: "替换参数 region（默认：REGION_SET）"
    required: true
  - name: "criteria"
    desc: "替换参数 criteria（默认：SELECTION_CRITERIA）"
    required: true
  - name: "mood"
    desc: "替换参数 mood（默认：MOOD）"
    required: true
---

# 生图 · Infographic / Edu Visual - Regional Cultural Atlas Poster

## 适用场景

适用于「图像与视觉设计」场景（来源：Nano Banana Pro）：Infographic / Edu Visual - Regional Cultural Atlas Poster

## 提示词正文

```text
2x2 grid, 16:9, do this for 4 under rated breakfasts of Southern hemisphere: INPUT = [{argument name="category" default="TOPIC_CATEGORY"} / {argument name="region" default="REGION_SET"} / {argument name="criteria" default="SELECTION_CRITERIA"} / {argument name="mood" default="MOOD"}]
MODE = no_hardcoding / inference_only

Run REGIONAL_CULTURAL_ATLAS_EXTRACTION:

CATEGORY_DNA := infer what type of thing is being compared, how it is used, why it matters, and what makes it visually recognizable

REGION_DNA[each] := infer local environment, visual culture, palette, typography attitude, textures, symbols, landscapes, tools, rituals, and social context

ITEM_SELECTION[each] := infer one overlooked or representative item that fits TOPIC_CATEGORY + REGION + SELECTION_CRITERIA

HERO_VISUAL[each] := infer the best visual treatment:
plated food, product close-up, ritual scene, tool layout, garment portrait, object still life, landscape-backed artifact, map-backed diagram, or symbolic vignette

COPY_SYSTEM[each] := generate:
- large item title
- short emotional tagline
- origin/location label
- 2–4 tiny descriptors
- stamp or badge phrase
- small contextual note

GRAPHIC_SYSTEM := infer torn paper, printed grid, muted color blocks, topographic lines, stamps, borders, halftone, atlas marks, and editorial spacing

Render:
A premium regional comparison poster where each panel feels locally specific but belongs to one unified cultural theme.

Forbidden:
hard-coded Southern Hemisphere, fixed breakfasts, fixed foods, fixed countries, fixed beige/red/green palette, fake local facts, random travel-poster clichés.
```

## 使用说明

- 关键变量/占位符：`{{category}}`、`{{region}}`、`{{criteria}}`、`{{mood}}`
- 所属分类：`image` / 海报信息图与商业视觉 · 正文语言：`en`
- 收录来源：[YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) · 开源协议：`CC-BY-4.0`
