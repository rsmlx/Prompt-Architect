---
id: "general-pc-womanized"
title: "角色 · Womanized"
original_title: "Womanized"
category: "general"
lang: "en"
tags: ["通用角色与待细分", "general", "prompts.chat", "structured", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "STRUCTURED"
variables: []
---

# 角色 · Womanized

## 适用场景

适用于「通用角色与待细分」场景（来源：prompts.chat）："nationality": "Italian",

## 提示词正文

```text
{
  "prompt": {
    "subject": {
      "name": "Elena",
      "age": 35,
      "nationality": "Italian",
      "appearance": {
        "complexion": "pale skin with delicate Mediterranean features",
        "eyes": "deep brown, with a lost and lifeless expression",
        "lips": "thin, with slightly smudged red lipstick",
        "hair": "brown, pulled back in a loose bun with strands framing her face",
        "build": "curvy, with a narrow waist and volume in proportion; slightly overweight but not overweight"
      },
      "expression": "defeated, resigned, no smile or conscious seduction; gaze imploringly directed at the viewer",
      "clothing": {
        "dress": "tight, very short black satin micro-dress with a low back and striking V-neckline",
        "shoes": "classic black pumps with slightly dirty soles",
        "accessories": {
          "handbag": "medium-sized black handbag held at hip level",
          "watch": "minimalist silver watch on her wrist"
        }
      },
      "pose": {
        "stance": "standing, weight resting on one leg, conveying weariness rather than elegance",
        "arms": "slightly detached from the body",
        "head": "turned three-quarters toward a side window, with an absent and lost gaze",
        "position": "in front of a wall or mirror"
      }
    },
    "environment": {
      "setting": "interior of a cheap, nondescript hotel room near a ring road",
      "details": {
        "bed": "unmade with white sheets",
        "curtains": "dirty beige, slightly drawn",
        "floor": "visible with harsh shadows",
        "mirror": "a wall mirror present"
      },
      "atmosphere": {
        "mood": "heavy, claustrophobic, melancholic, and expectant",
        "contrast": "stark contrast between the elegant dress and the dingy surroundings"
      },
      "lighting": {
        "type": "mixed lighting",
        "sources": [
          "soft natural light from the side window",
          "warm, dark, harsh artificial light from a bedside lamp"
        ],
        "effect": "harsh shadows cast on the floor and figure; sharp, defined shadows"
      }
    },
    "composition": {
      "type": "full-length, standing, vertical portrait",
      "aspect_ratio": "9:16",
      "camera_angle": "slightly low-angle to emphasize solitude and vulnerability",
      "framing": {
        "subject_size": "occupies approximately two-thirds of the frame",
        "space": "space above the head and below the feet to emphasize height and solitude"
      },
      "style": "RAW photography, ultra-realistic, sharp, high definition, photojournalistic look",
      "camera_specs": {
        "model": "Sony A7R IV",
        "lens": "35mm f/1.4",
        "effect": "natural perspective with a shallow depth of field"
      },
      "quality": "Ultra HD resolution, 8K quality, extremely sharp details and textures, visible skin texture with imperfections, no softening filter"
    },
    "technical": {
      "version": "6",
      "negative_prompts": [
        "smile",
        "happy expression",
        "heavy and glossy makeup",
        "forced or model-like poses",
        "luxurious surroundings",
        "excessive blur",
        "strong bokeh",
        "Instagram filter",
        "oversaturated colors",
        "glossy look",
        "digitally altered body",
        "erased wrinkles",
        "unrealistic lighting effects"
      ]
    }
  }
}
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 正文语言：`en`（保留原始语言正文以保证最佳指令遵循度；如需改写为中文/英文，可要求智能体按需转换）。
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
