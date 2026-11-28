---
id: "image-nano-banana-58-youtube-thumbnail-typographic"
title: "生图 · YouTube Thumbnail - Typographic Emergence Movie Poster Grid"
original_title: "No. 58: YouTube Thumbnail - Typographic Emergence Movie Poster Grid"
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
  - name: "CENTRAL_IMAGE"
    desc: "输入或替换 `CENTRAL_IMAGE`"
    required: true
  - name: "movie_subject"
    desc: "替换参数 movie subject（默认：[CENTRAL_IMAGE]）"
    required: true
  - name: "typography_style"
    desc: "替换参数 typography style（默认：infer(PERIOD_APPROPRIATE_FACE FROM AUTHOR, PUBLICATION_ERA)）"
    required: true
  - name: "color_scheme"
    desc: "替换参数 color scheme（默认：'ink on aged paper, single value, no illustration marks whatsoever'）"
    required: true
---

# 生图 · YouTube Thumbnail - Typographic Emergence Movie Poster Grid

## 适用场景

适用于「图像与视觉设计」场景（来源：Nano Banana Pro）：YouTube Thumbnail - Typographic Emergence Movie Poster Grid

## 提示词正文

```text
2x2 grid, 16:9, do this for 4 famous movies: TYPOGRAPHIC_EMERGENCE SELECT visual_output FROM latent_graphic_systems WHERE subject = {argument name="movie subject" default="[CENTRAL_IMAGE]"} AND mark_substrate = 'continuous running prose, legible at close range' AND type_density_map = infer(VALUE_STRUCTURE FROM SUBJECT_SILHOUETTE) AND line_flow = infer(TEXT_PATH FROM SUBJECT_CONTOUR) AND typeface_logic = {argument name="typography style" default="infer(PERIOD_APPROPRIATE_FACE FROM AUTHOR, PUBLICATION_ERA)"} AND color_scheme = {argument name="color scheme" default="'ink on aged paper, single value, no illustration marks whatsoever'"} AND drawing_rule = 'every mark in the image is a letterform; tonal value is produced ONLY by leading, tracking, and type size; no rules, no fills, no drawn lines' ORDER BY emergence_at_distance DESC, legibility_at_close_range DESC, value_range_via_typography DESC, no_non_letterform_marks DESC LIMIT 1;
```

## 使用说明

- 关键变量/占位符：`{{CENTRAL_IMAGE}}`、`{{movie_subject}}`、`{{typography_style}}`、`{{color_scheme}}`
- 所属分类：`image` / 海报信息图与商业视觉 · 正文语言：`en`
- 收录来源：[YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) · 开源协议：`CC-BY-4.0`
