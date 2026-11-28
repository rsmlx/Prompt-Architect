---
id: "image-nano-banana-32-infographic-edu-visual-handw"
title: "生图 · Infographic / Edu Visual - Handwritten Memo Recipe Illustration"
original_title: "No. 32: Infographic / Edu Visual - Handwritten Memo Recipe Illustration"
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
  - name: "dish_name_left"
    desc: "替换参数 dish name left（默认：Green Curry）"
    required: true
  - name: "dish_name_right"
    desc: "替换参数 dish name right（默认：Tom Yum Goong）"
    required: true
  - name: "color_theme"
    desc: "替换参数 color theme（默认：organic natural colors）"
    required: true
---

# 生图 · Infographic / Edu Visual - Handwritten Memo Recipe Illustration

## 适用场景

适用于「图像与视觉设计」场景（来源：Nano Banana Pro）：Infographic / Edu Visual - Handwritten Memo Recipe Illustration

## 提示词正文

```text
[Input Data]
- Dish Name (Left Page): {argument name="dish name left" default="Green Curry"}
- Ingredients List (Left Page): {ingredientsLeft}
- Cooking Steps (Left Page): ①{stepLeft1} → ②{stepLeft2} → ③{stepLeft3}
- Dish Name (Right Page): {argument name="dish name right" default="Tom Yum Goong"}
- Ingredients List (Right Page): {ingredientsRight}
- Cooking Steps (Right Page): ①{stepRight1} → ②{stepRight2} → ③{stepRight3}
- Color Theme: {argument name="color theme" default="organic natural colors"}

[Structure and Layout Specifications]
- Style: A flat 2D handwritten-style infographic recipe illustration drawn on a piece of rustic off-white notepad paper (grid paper) with thin grid lines and warm paper texture.
- Background and Composition Constraints: Do not draw physical books, three-dimensional notebook outlines, page thickness, shadows, or realistic photo background elements like wooden tables (Absolutely NO wooden table, NO realistic book mockup, NO book thickness, NO notebook pages, NO realistic photo background. It must be a flat 2D vector layout directly on the textured grid notepad paper canvas).
- Left Side Layout:
  - Large handwritten Japanese title "{dishLeft}" at the top.
  - Below that, the ingredient list "{ingredientsLeft}" drawn with neat vertical bullet points in handwritten Japanese and simple food illustrations.
  - The lower half features cooking steps "①{stepLeft1} → ②{stepLeft2} → ③{stepLeft3}" arranged in a horizontal or vertical arrow flow. Include cute hand-drawn illustrations that match each step's content (e.g., cutting, stir-frying, simmering).
  - A delicious-looking illustration of the finished "{dishLeft}" dish in the bottom left.
- Right Side Layout:
  - Large handwritten Japanese title "{dishRight}" at the top.
  - Below that, the ingredient list "{ingredientsRight}" drawn in handwritten Japanese with simple food illustrations.
  - The lower half features cooking steps "①{stepRight1} → ②{stepRight2} → ③{stepRight3}" arranged in a horizontal or vertical arrow flow. Include cute hand-drawn illustrations matching each step's content.
  - A delicious-looking illustration of the finished "{dishRight}" dish in the bottom right.
- Colors: A gentle, warm organic tone based on "{colorTheme}".

[Quality and Exclusion Constraints (Mandatory)]
- Absolutely no date-related elements like dates (e.g., "8/7"), days of the week (e.g., "SUN"), calendar frames, or date stamps (NO date stamp, NO calendar, NO day of the week, NO timeline stamp).
- Fonts should be friendly handwritten-style Japanese (Gothic or rounded) accurately drawing the input Japanese without distortion or spelling errors.

- Aspect Ratio: --ar 4:3
```

## 使用说明

- 关键变量/占位符：`{{dish_name_left}}`、`{{dish_name_right}}`、`{{color_theme}}`
- 所属分类：`image` / 海报信息图与商业视觉 · 正文语言：`en`
- 收录来源：[YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) · 开源协议：`CC-BY-4.0`
