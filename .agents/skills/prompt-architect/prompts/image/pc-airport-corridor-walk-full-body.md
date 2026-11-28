---
id: "image-pc-airport-corridor-walk-full-body"
title: "生图 · Airport Corridor Walk (full-body)"
original_title: "Airport Corridor Walk (full-body)"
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

# 生图 · Airport Corridor Walk (full-body)

## 适用场景

适用于「图像与视觉设计」场景（来源：prompts.chat）："category": "AIRPORT_CORRIDOR_FULLBODY",

## 提示词正文

```text
{
  "category": "AIRPORT_CORRIDOR_FULLBODY",
  "subject": {
    "demographics": "Adult woman, 21-27, Turkish-looking.",
    "hair": {
      "color": "Dark brown",
      "style": "Low ponytail, travel-day casual",
      "texture": "Natural strands, slight flyaways",
      "movement": "Subtle motion from walking"
    },
    "face": {
      "eyes": "Bright, awake",
      "skin_details": "Real texture, no filter",
      "makeup": "Minimal travel-friendly look"
    },
    "clothing": {
      "outfit": "Travel chic: coat + comfy pants + sneakers (no logos)",
      "fabric": "Realistic wrinkles at knees/elbows"
    },
    "accessories": {
      "items": ["Rolling suitcase (no branding)", "Small tote (no logos)"],
      "jewelry": ["Small silver hoops"]
    }
  },
  "pose": {
    "type": "Full-body walking candid",
    "orientation": "Mid-stride, slight lookback",
    "hands": "One hand on suitcase handle, other holding tote strap",
    "gaze": "Lookback toward camera, subtle smile",
    "posture": "Relaxed, confident traveler"
  },
  "setting": {
    "environment": "Airport corridor",
    "background_elements": [
      "Soft overhead lights",
      "Motion blur in distant travelers (no faces identifiable)",
      "Glossy floor reflections"
    ],
    "depth": "Subject sharp; background softened with motion"
  },
  "camera": {
    "shot_type": "Full-body travel photo",
    "angle": "Eye-level",
    "focal_length_equivalent": "26mm phone or 35mm editorial",
    "framing": "4:5",
    "focus": "Face readable, outfit sharp"
  },
  "lighting": {
    "source": "Overhead airport lighting",
    "highlights": "Natural reflections on floor",
    "shadows": "Soft, realistic"
  },
  "mood_and_expression": {
    "tone": "Travel-day stylish, candid",
    "expression": "Friendly micro-smile"
  },
  "style_and_realism": {
    "style": "Photorealistic UGC travel",
    "imperfections": "Slight tilt, mild noise"
  },
  "technical_details": {
    "aspect_ratio": "4:5",
    "noise": "Mild",
    "motion_blur": "Background only"
  },
  "constraints": {
    "adult_only": true,
    "no_text": true,
    "no_logos": true,
    "no_watermarks": true
  },
  "negative_prompt": [
    "readable signage", "logos",
    "extra limbs", "warped suitcase",
    "plastic skin", "cgi"
  ]
}
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`image` / 摄影写实与人像 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
