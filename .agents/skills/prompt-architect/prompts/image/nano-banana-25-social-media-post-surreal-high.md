---
id: "image-nano-banana-25-social-media-post-surreal-high"
title: "生图 · Social Media Post - Surreal High-Fashion Portrait Prompt for Nano Banana Pro"
original_title: "No. 25: Social Media Post - Surreal High-Fashion Portrait Prompt for Nano Banana Pro"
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
  - name: "vibe_title"
    desc: "替换参数 vibe title（默认：The Weighted Silence of the Aftermath）"
    required: true
  - name: "subject_identity"
    desc: "替换参数 subject identity（默认：The Protagonist）"
    required: true
---

# 生图 · Social Media Post - Surreal High-Fashion Portrait Prompt for Nano Banana Pro

## 适用场景

适用于「图像与视觉设计」场景（来源：Nano Banana Pro）：Social Media Post - Surreal High-Fashion Portrait Prompt for Nano Banana Pro

## 提示词正文

```text
{
  "vibe_title_en": "{argument name="vibe title" default="The Weighted Silence of the Aftermath"}",
  "master_prompt": "A voyeuristic 200mm telephoto shot of The Protagonist in the heavy stillness of an aftermath. Shot through a partially open, moth-eaten velvet curtain, creating heavy foreground occlusion. The subject slumps heavily against a damp, decaying stone wall in a dimly lit, abandoned backstage crypt. They wear a deconstructed, voluminous ivory silk garment, dirtied at the hem. Suspended symmetrically around them by taut pearl strings and thin steel wires are multiple pristine white porcelain masks with glossy red lips, treated as a high-budget physical practical effect. The subject's head hangs low, shoulders dropped in beautiful disarray. High-fashion makeup: extreme matte porcelain skin, smudged glossy obsidian eyelids, blurred oxblood lip stain. Hair: long, disheveled architectural wet-look waves in icy silver-blonde. Lighting: Blue hour ambient light spilling from above, dim, indirect cool tones with deep chiaroscuro shadows. Shot on Hasselblad H6D-100c, 200mm f/2.8 lens, Kodak Portra 800. Hyper-realistic skin pores, tangible fabric weaves, heavy analog film grain. NO NEON.",
  "meta": {
    "intent": "Create a surreal, high-fashion editorial portrait combining heavy aftermath emotion with physical impossibility and voyeuristic framing.",
    "priorities": "Voyeuristic composition, practical surrealism, cinematic blue hour lighting, heavy analog texture.",
    "device_profile": "Hasselblad H6D-100c"
  },
  "frame": {
    "aspect": "3:4",
    "composition": "Heavy foreground occlusion framing a central subject",
    "layout": "Voyeuristic long-lens compression",
    "camera_angle": "Slightly distant, eye-level observation",
    "tilt_roll_degrees": "0"
  },
  "subject": {
    "gender": "Female",
    "identity": "{argument name="subject identity" default="The Protagonist"}",
    "demographics": "Ageless adult",
    "face": "Exhausted, serene, heavy-lidded",
    "hair": "Long, disheveled architectural wet-look waves, icy silver-blonde",
    "makeup": "Extreme matte porcelain foundation, smudged glossy obsidian eyelids, blurred oxblood lip stain",
    "body": "Relaxed, weighted, slumped posture",
    "expression": "Quiet exhaustion, aftermath calm",
    "pose": "Leaning heavily against a wall, shoulders dropped, beautiful disarray"
  },
  "wardrobe_accessories": {
    "garments": [
      {
        "item": "Deconstructed draped gown",
        "material": "Ivory silk, dirtied at the hem",
        "color": "Ivory",
        "fit": "Voluminous, loose"
      }
    ],
    "accessories": [
      {
        "item": "Suspended masks",
        "color": "White and red",
        "material": "Porcelain, pearls, steel wire",
        "brand_style": "Avant-garde theater prop"
      },
      {
        "item": "Crucifix necklace",
        "color": "Silver",
        "material": "Metal",
        "brand_style": "Gothic antique"
      }
    ]
  },
  "environment": {
    "setting": "Abandoned backstage crypt",
    "details": "Damp, decaying stone walls, moth-eaten velvet curtains"
  }
}
```

## 使用说明

- 关键变量/占位符：`{{vibe_title}}`、`{{subject_identity}}`
- 所属分类：`image` / 摄影写实与人像 · 正文语言：`en`
- 收录来源：[YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) · 开源协议：`CC-BY-4.0`
