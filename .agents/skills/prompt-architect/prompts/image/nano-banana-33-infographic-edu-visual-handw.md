---
id: "image-nano-banana-33-infographic-edu-visual-handw"
title: "生图 · Infographic / Edu Visual - Handwritten Style 3-Step Process Slide"
original_title: "No. 33: Infographic / Edu Visual - Handwritten Style 3-Step Process Slide"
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
  - name: "main_title"
    desc: "替换参数 main title（默认：3-Step Flowchart for Night Shift Introduction）"
    required: true
  - name: "step_1_title"
    desc: "替换参数 step 1 title（默认：Day Shift Mastery）"
    required: true
  - name: "color_theme"
    desc: "替换参数 color theme（默认：green）"
    required: true
---

# 生图 · Infographic / Edu Visual - Handwritten Style 3-Step Process Slide

## 适用场景

适用于「图像与视觉设计」场景（来源：Nano Banana Pro）：Infographic / Edu Visual - Handwritten Style 3-Step Process Slide

## 提示词正文

```text
[Input Data]
- Overall Title: {argument name="main title" default="3-Step Flowchart for Night Shift Introduction"}
- Step 1: Title "{argument name="step 1 title" default="Day Shift Mastery"}" / Period "{step1Period}" / Description "{step1Desc}"
- Step 2: Title "{step2Title}" / Period "{step2Period}" / Description "{step2Desc}"
- Step 3: Title "{step3Title}" / Period "{step3Period}" / Description "{step3Desc}"
- Color Theme: {argument name="color theme" default="green"}

[Structure and Layout Specifications]
- Style: A clean and friendly 3-step flowchart illustration suitable for Japanese business slides, educational manuals, or internal documents. 16:9 landscape slide configuration.
- Background: Clean off-white or solid white background.
- Top Title:
  - Place "Figure 3" or a step badge in the upper left, and to its right, draw a large Japanese main title "{mainTitle}" in a bold, easy-to-read Gothic font. Place a small, clean abstract logo mark at the right edge.
- Step Card Arrangement:
  - Three beautiful rectangular cards arranged side-by-side. Placed in order from left to right, connected by thick arrows. Each card border is color-coded neatly according to the color theme ({colorTheme}).
- Card 1 (Left) Interior:
  - Draw a circular badge "1" and the Japanese title "{step1Title}" prominently. Below that, a capsule label saying "{step1Period}".
  - In the center, place an illustration of a Japanese woman with a gentle hand-drawn touch taking notes, and a window showing the sun.
  - At the bottom, place the Japanese description "{step1Desc}".
- Card 2 (Center) Interior:
  - Draw a circular badge "2" and the Japanese title "{step2Title}" prominently. Below that, a capsule label saying "{step2Period}".
  - In the center, place an illustration of two Japanese women with a flashlight, night sky, and buildings.
  - At the bottom, place the Japanese description "{step2Desc}".
- Card 3 (Right) Interior:
  - Draw a circular badge "3" and the Japanese title "{step3Title}" prominently. Below that, a capsule label saying "{step3Period}".
  - In the center, place an illustration of the night sky and crescent moon, and a Japanese woman smiling with a victory pose.
  - At the bottom, place the Japanese description "{step3Desc}".

[Quality and Font Specifications]
- Simple, clean 2D illustration, flat design, crisp clear line art.
- All text must be accurately drawn in readable Japanese fonts (Gothic) without spelling errors.
- Exclude all 3D effects, shadows, laptop mockup backgrounds, or camera tilt; display the flat diagram itself across the entire screen.

- Aspect Ratio: --ar 16:9
```

## 使用说明

- 关键变量/占位符：`{{main_title}}`、`{{step_1_title}}`、`{{color_theme}}`
- 所属分类：`image` / 海报信息图与商业视觉 · 正文语言：`en`
- 收录来源：[YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) · 开源协议：`CC-BY-4.0`
