---
id: "lifestyle-pc-from-photo-to-lego-minifigure"
title: "生活 · From Photo to LEGO Minifigure 🧱"
original_title: "From Photo to LEGO Minifigure 🧱"
category: "lifestyle"
subcategory: "健康医疗与饮食厨房"
lang: "en"
tags: ["生活服务、健康与创意娱乐", "lifestyle", "健康医疗与饮食厨房", "prompts.chat", "structured", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "STRUCTURED"
variables: []
---

# 生活 · From Photo to LEGO Minifigure 🧱

## 适用场景

适用于「生活服务、健康与创意娱乐」场景（来源：prompts.chat）："title": "Personalized LEGO Minifigure Collectible Generator",

## 提示词正文

```text
{
  "prompt": {
    "title": "Personalized LEGO Minifigure Collectible Generator",
    "concept": "Transform the person in the reference image into a premium, highly detailed, classic LEGO minifigure collectible. The result must look like a professionally manufactured physical LEGO toy photographed in a high-end product photography studio.",

    "reference_image_analysis": {
      "instruction": "Analyze the reference photograph before designing the minifigure.",
      "identify_and_preserve": [
        "Distinctive facial characteristics",
        "Face shape and proportions",
        "Hair color, hairstyle, and hair volume",
        "Eyebrows and characteristic expression",
        "Glasses and eyewear",
        "Facial hair, beard, and moustache",
        "Original clothing and dominant colors",
        "Logos, typography, and recognizable clothing graphics",
        "Jewelry, watches, bags, and personal accessories",
        "Other distinctive visual characteristics"
      ],
      "identity_priority": "The resulting minifigure should be immediately recognizable as the person in the reference image, despite the simplified LEGO facial design."
    },

    "character_construction": {
      "design_language": "Authentic classic LEGO minifigure construction with premium collectible detailing.",
      "head": {
        "shape": "Classic cylindrical LEGO minifigure head",
        "material": "Glossy injection-molded plastic",
        "color": "Traditional LEGO yellow or appropriate LEGO skin-tone color",
        "face": "Printed LEGO facial graphics",
        "eyes": "Classic expressive LEGO eyes with black pupils and white highlights",
        "eyebrows": "Printed eyebrows matching the subject",
        "expression": "Friendly, confident, natural expression",
        "facial_hair": "Precisely printed stubble, beard, or moustache when present"
      },

      "hair": {
        "construction": "Separate molded LEGO hairpiece",
        "material": "Glossy ABS plastic",
        "style": "Reproduce the reference hairstyle using recognizable molded hair geometry",
        "details": "Individual molded hair sections, realistic plastic reflections, accurate hair color"
      },

      "eyewear": {
        "instruction": "Reproduce glasses and sunglasses as separate miniature LEGO-compatible accessories when present.",
        "style": "Accurate frame shape, color, and proportions."
      },

      "torso": {
        "shape": "Classic LEGO minifigure torso",
        "clothing": "Reproduce the original outfit using clean printed graphics.",
        "graphics": "Preserve recognizable logos, lettering, color combinations, pockets, collars, and clothing details.",
        "texture": "Smooth plastic with printed designs. Never use realistic fabric textures.",
        "finish": "Premium glossy molded plastic."
      },

      "arms": {
        "shape": "Classic cylindrical LEGO arms",
        "proportions": "Authentic minifigure dimensions",
        "color": "Match the reference clothing"
      },

      "hands": {
        "shape": "Traditional C-shaped LEGO hands",
        "color": "Match the minifigure head color"
      },

      "legs": {
        "shape": "Classic rigid LEGO minifigure legs",
        "proportions": "Short, blocky, connected LEGO legs",
        "details": "Printed trousers, shoes, and other recognizable clothing details where appropriate"
      },

      "accessories": {
        "instruction": "Recreate recognizable personal accessories as miniature molded LEGO elements.",
        "examples": [
          "Glasses",
          "Watches",
          "Headphones",
          "Backpacks",
          "Bags",
          "Hats",
          "Jewelry",
          "Professional equipment",
          "Personal objects"
        ],
        "rule": "Only include accessories supported by the reference photograph."
      }
    },

    "material_and_rendering": {
      "material": "High-quality injection-molded ABS plastic",
      "surface": "Smooth, polished, glossy plastic",
      "reflections": "Subtle controlled studio reflections",
      "edges": "Precise molded edges and authentic LEGO geometry",
      "printing": "Sharp, clean, high-resolution printed graphics",
      "realism": "Photorealistic physical toy rendering",
      "quality": "Premium collectible product visualization"
    },

    "composition": {
      "subject_count": 1,
      "position": "Precisely centered in the frame",
      "pose": "Standing upright in a natural neutral minifigure pose",
      "orientation": "Front-facing with a subtle three-quarter angle",
      "framing": "Complete character visible from hair to feet",
      "scale": "Character occupies approximately 75 to 85 percent of the image height",
      "symmetry": "Balanced composition with equal visual breathing room",
      "camera": "Professional product photography, slightly elevated three-quarter perspective"
    },

    "background": {
      "type": "Pure white seamless studio background",
      "color": "#FFFFFF",
      "environment": "No scenery, no diorama, no LEGO bricks, no furniture, no props",
      "shadows": "Very subtle natural contact shadow beneath the character",
      "distractions": "Absolutely none"
    },

    "lighting": {
      "style": "Premium commercial studio lighting",
      "key_light": "Large softbox positioned at 45 degrees",
      "fill_light": "Soft frontal fill light",
      "rim_light": "Subtle highlights around the hair and shoulders",
      "shadows": "Soft realistic shadows",
      "exposure": "Bright, balanced, clean exposure"
    },

    "miniature_effect": {
      "concept": "The character must look like a real, tiny physical collectible toy photographed using professional macro photography.",
      "camera_style": "Macro product photography",
      "lens": "90mm to 105mm macro lens aesthetic",
      "depth_of_field": "Moderately shallow depth of field, keeping the entire minifigure sharp.",
      "focus": "Sharp focus on the face, hair, torso, and clothing details.",
      "perspective": "Natural miniature toy photography perspective",
      "scale_illusion": "Subtle optical characteristics that communicate physical miniature scale without distorting the character.",
      "background_blur": "Not applicable to the pure white seamless background."
    },

    "visual_consistency": {
      "priority_1": "Authentic LEGO minifigure anatomy",
      "priority_2": "Recognizable personal identity",
      "priority_3": "Accurate clothing and accessories",
      "priority_4": "Premium glossy plastic materials",
      "priority_5": "Consistent studio product photography",
      "rule": "Never convert the character into a realistic human, action figure, Funko Pop, or generic cartoon character."
    },

    "negative_prompt": [
      "Realistic human anatomy",
      "Human skin texture",
      "Photorealistic human face",
      "Funko Pop proportions",
      "Action figure anatomy",
      "Soft organic body shapes",
      "Long human-like legs",
      "Realistic fabric",
      "Cloth wrinkles",
      "Oversized hands",
      "Deformed LEGO parts",
      "Missing accessories",
      "Incorrect hairstyle",
      "Unrecognizable facial characteristics",
      "Extra limbs",
      "Multiple characters",
      "Background scenery",
      "LEGO diorama",
      "Colored background",
      "Text outside the character",
      "Watermarks",
      "Packaging",
      "Display stands",
      "Cropped feet",
      "Cropped hair"
    ],

    "output_settings": {
      "format": "Photorealistic 3D render",
      "aspect_ratio": "2:3",
      "resolution": "High resolution",
      "background": "Pure white",
      "subject": "One complete centered LEGO minifigure",
      "presentation": "Premium collectible studio product photograph"
    }
  }
}
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`lifestyle` / 健康医疗与饮食厨房 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
