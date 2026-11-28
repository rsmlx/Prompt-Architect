---
id: "image-pc-the-covert-exchange-in-the-fog"
title: "生图 · The Covert Exchange in the Fog"
original_title: "The Covert Exchange in the Fog"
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

# 生图 · The Covert Exchange in the Fog

## 适用场景

适用于「图像与视觉设计」场景（来源：prompts.chat）："prompt": "You will perform an image edit using the people from the provided photos as the main subjects. Preserve their core likeness. Create an Ultra-Photo...

## 提示词正文

```text
{
  "prompt": "You will perform an image edit using the people from the provided photos as the main subjects. Preserve their core likeness. Create an Ultra-Photorealistic, Movie-Quality scene depicting Subject 1 (male) and Subject 2 (female) involved in a covert exchange on a foggy train platform in 1940s London. The image must be photorealistic, featuring cinematic lighting and highly detailed textures of wool and steam. The aesthetic should look like it was shot on Arri Alexa with a cinematic depth of field, capturing the tension and romance of a noir thriller.",
  "details": {
    "year": "1944",
    "genre": "Cinematic Photorealism",
    "location": "A dimly lit, steam-filled railway platform in London at night, with the blurred silhouette of a locomotive in the background.",
    "lighting": [
      "Dramatic chiaroscuro",
      "Volumetric lighting through steam",
      "Cold atmospheric backlight",
      "Warm tungsten practical light from a station lamp"
    ],
    "camera_angle": "Over-the-shoulder close-up shot, focusing on the faces and the subtle hand exchange.",
    "emotion": [
      "Secretive",
      "Urgent",
      "Melancholic",
      "Tense"
    ],
    "color_palette": [
      "Steel blue",
      "Charcoal grey",
      "Sepia highlights",
      "Deep crimson"
    ],
    "atmosphere": [
      "Noir",
      "Mysterious",
      "Cinematic",
      "Foggy"
    ],
    "environmental_elements": "Thick billowing steam from the train engine, wet cobblestones reflecting light, vintage leather suitcases in the periphery.",
    "subject1": {
      "costume": "A textured heavy wool trench coat, a fedora hat slightly tipped forward, and leather gloves.",
      "subject_expression": "Stoic and alert, eyes darting to the side to check for surveillance.",
      "subject_action": "Discreetly slipping a small, sealed envelope into Subject 2's hand."
    },
    "negative_prompt": {
      "exclude_visuals": [
        "bright daylight",
        "modern technology",
        "smartphones",
        "digital watches",
        "modern architecture"
      ],
      "exclude_styles": [
        "cartoon",
        "3d render",
        "anime",
        "oil painting",
        "sketch",
        "low resolution"
      ],
      "exclude_colors": [
        "neon green",
        "fluorescent pink",
        "oversaturated colors"
      ],
      "exclude_objects": [
        "cars",
        "airplanes",
        "plastic"
      ]
    },
    "subject2": {
      "costume": "A tailored 1940s skirt suit with a fur collar, a pillbox hat with a small mesh veil, and red lipstick.",
      "subject_expression": "Anxious but composed, biting her lip slightly, looking intently at Subject 1.",
      "subject_action": "Grasping Subject 1's hand tightly while receiving the envelope, pulling her coat closer."
    }
  }
}
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`image` / 摄影写实与人像 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
