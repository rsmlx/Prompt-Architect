---
id: "image-pc-museum-steps-full-body-cultural"
title: "生图 · Museum Steps (full-body, cultural)"
original_title: "Museum Steps (full-body, cultural)"
category: "image"
subcategory: "摄影写实与人像"
lang: "en"
tags: ["图像与视觉设计", "image", "摄影写实与人像", "prompts.chat", "structured", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "STRUCTURED"
variables: []
---

# 生图 · Museum Steps (full-body, cultural)

## 适用场景

适用于「图像与视觉设计」场景（来源：prompts.chat）："category": "MUSEUM_STEPS_FULLBODY",

## 提示词正文

```text
{
  "category": "MUSEUM_STEPS_FULLBODY",
  "subject": {
    "demographics": "Adult woman, 21-27, Turkish-looking, artsy vibe.",
    "hair": {
      "color": "Dark brown",
      "style": "Loose waves, tucked behind one ear",
      "texture": "Natural strands, slight flyaways"
    },
    "face": {
      "eyes": "Thoughtful, warm",
      "skin_details": "Natural texture, no smoothing"
    },
    "clothing": {
      "outfit": "Minimal chic black outfit + light coat (no logos)",
      "fabric": "Textile weave visible"
    },
    "accessories": {
      "jewelry": ["Silver hoops"]
    }
  },
  "pose": {
    "type": "Seated full-body",
    "orientation": "Sitting on steps, ankles crossed",
    "hands": "One hand resting on knee, other near chin",
    "gaze": "Soft eye contact, calm",
    "posture": "Relaxed, composed"
  },
  "setting": {
    "environment": "Museum exterior steps",
    "background_elements": [
      "Stone texture with realistic pores and wear",
      "Soft daylight",
      "No readable plaques/signage"
    ],
    "depth": "Subject sharp, background softly blurred"
  },
  "camera": {
    "shot_type": "Full-body portrait",
    "angle": "Slightly low angle for elegance",
    "focal_length_equivalent": "35-50mm editorial",
    "framing": "4:5",
    "focus": "Face + hands sharp, background soft"
  },
  "lighting": {
    "source": "Natural daylight",
    "direction": "Soft front-side",
    "shadows": "Gentle, realistic"
  },
  "mood_and_expression": {
    "tone": "Artsy, calm, confident",
    "expression": "Subtle smile, thoughtful eyes"
  },
  "style_and_realism": {
    "style": "Photoreal editorial lifestyle",
    "imperfections": "Natural hair flyaways preserved"
  },
  "technical_details": {
    "aspect_ratio": "4:5",
    "noise": "Very mild",
    "sharpness": "Crisp facial detail"
  },
  "constraints": {
    "adult_only": true,
    "no_text": true,
    "no_logos": true,
    "no_watermarks": true
  },
  "negative_prompt": [
    "readable text", "logos", "watermark",
    "extra fingers", "warped steps",
    "plastic skin", "cgi"
  ]
}
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`image` / 摄影写实与人像 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
