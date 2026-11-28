---
id: "image-nano-banana-69-comic-storyboard-cyberpunk-d"
title: "生图 · Comic / Storyboard - Cyberpunk Detective Movie Still"
original_title: "No. 69: Comic / Storyboard - Cyberpunk Detective Movie Still"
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
  - name: "title"
    desc: "替换参数 title（默认：Cyberpunk Detective）"
    required: true
  - name: "description"
    desc: "替换参数 description（默认：A cinematic cyberpunk scene viewed through a rain-soaked car window. Neon reflections dance across the glass while a handsome futuristic detective sits in the driver's seat wearing a heavy dark coat. A woman wearing a glowing translucent yellow jacket looks toward him. Flying vehicles move through a foggy futuristic city in the background.）"
    required: true
---

# 生图 · Comic / Storyboard - Cyberpunk Detective Movie Still

## 适用场景

适用于「图像与视觉设计」场景（来源：Nano Banana Pro）：Comic / Storyboard - Cyberpunk Detective Movie Still

## 提示词正文

```text
{
  "title": "{argument name="title" default="Cyberpunk Detective"}",

  "image_description": "{argument name="description" default="A cinematic cyberpunk scene viewed through a rain-soaked car window. Neon reflections dance across the glass while a handsome futuristic detective sits in the driver's seat wearing a heavy dark coat. A woman wearing a glowing translucent yellow jacket looks toward him. Flying vehicles move through a foggy futuristic city in the background."}",

  "characters": [
    {
      "role": "Futuristic Detective",
      "position": "Driver's Seat",
      "appearance": "Handsome, serious expression, heavy dark coat",
      "focus": "Sharp Focus"
    },
    {
      "role": "Mysterious Woman",
      "position": "Passenger Seat",
      "appearance": "Dark hair, glowing translucent yellow jacket",
      "expression": "Quietly observing the detective",
      "focus": "Slightly softer focus"
    }
  ],

  "setting": {
    "location": "Futuristic Vehicle Interior",
    "cityscape": "Foggy cyberpunk megacity",
    "background_elements": [
      "Flying vehicles",
      "Neon billboards",
      "Rain-covered glass",
      "Holographic lights"
    ]
  },

  "cinematography": {
    "shot_type": "Medium Close-Up",
    "camera_angle": "Eye Level",
    "lens": "50mm Anamorphic Lens",
    "depth_of_field": "Shallow",
    "composition": "Movie Still"
  },

  "lighting": {
    "type": "Cinematic Lighting",
    "effects": [
      "Neon Reflections",
      "Volumetric Lighting",
      "Rain Refractions",
      "Soft Ambient Glow"
    ]
  },

  "mood": [
    "Moody",
    "Mysterious",
    "Futuristic",
    "Emotional"
  ],

  "color_palette": [
    "Blue",
    "Cyan",
    "Yellow"
  ],

  "quality": {
    "style": "Hollywood Blockbuster",
    "realism": "Ultra Photorealistic",
    "resolution": "8K",
    "details": [
      "Perfect Reflections",
      "Photorealistic Faces",
      "Film Grain",
      "Volumetric Fog",
      "Realistic Depth of Field",
      "Award-Winning Cinematography",
      "IMAX Quality",
      "Cinematic Storytelling",
      "Masterpiece"
    ]
  }
}
```

## 使用说明

- 关键变量/占位符：`{{title}}`、`{{description}}`
- 所属分类：`image` / 摄影写实与人像 · 正文语言：`en`
- 收录来源：[YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) · 开源协议：`CC-BY-4.0`
