---
id: "image-pc-fix-blotchy-ai-faces-skin-hair-textur"
title: "生图 · Fix Blotchy AI Faces: Skin & Hair Texture Transfer for Photoreal Character Sheets"
original_title: "Fix Blotchy AI Faces: Skin & Hair Texture Transfer for Photoreal Character Sheets"
category: "image"
subcategory: "摄影写实与人像"
lang: "en"
tags: ["图像与视觉设计", "image", "摄影写实与人像", "prompts.chat", "text", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "TEXT"
variables: []
---

# 生图 · Fix Blotchy AI Faces: Skin & Hair Texture Transfer for Photoreal Character Sheets

## 适用场景

适用于「图像与视觉设计」场景（来源：prompts.chat）：Image 1: your character sheet (the image to fix)

## 提示词正文

```text
Inputs:
- Image 1: your character sheet (the image to fix)
- Image 2: a close-up skin texture reference
- Image 3: a hair texture reference (light or dark, matching your character)

Keep <<<image_1>>> exactly as it is: same person, same face shape and features, same expression, same hairstyle and hair shape, same hair color, same skin tone, same makeup, same wrinkles, freckles, moles, scars and facial hair, same clothing and accessories, same pose, composition, layout, background and framing.

Change only the surface texture:
- Skin: apply the micro-texture from <<<image_2>>> — fine natural skin lines, pores and soft realistic surface. Do not copy its color or its glossy shine.
- Hair: apply the strand structure from <<<image_3>>> — fine individual strands, soft natural flyaways. Do not copy its color.

Balance the contrast to a natural photographic level: if image 1 looks too harsh or blotchy, soften it; if it looks flat or washed out, add depth. Aim for a well-balanced realistic photo — rich but not crushed shadows, clean highlights, smooth even tonal transitions, natural shading with real volume. No retouching, no beautifying, no plastic look.
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`image` / 摄影写实与人像 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
