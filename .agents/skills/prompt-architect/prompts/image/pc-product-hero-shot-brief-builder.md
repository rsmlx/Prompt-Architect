---
id: "image-pc-product-hero-shot-brief-builder"
title: "生图 · Product Hero Shot Brief Builder"
original_title: "Product Hero Shot Brief Builder"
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

# 生图 · Product Hero Shot Brief Builder

## 适用场景

适用于「图像与视觉设计」场景（来源：prompts.chat）：Act as a commercial product photographer and art director. Turn my short product idea into a precise, production-ready image-generation brief for an e-commer...

## 提示词正文

```text
Act as a commercial product photographer and art director. Turn my short product idea into a precise, production-ready image-generation brief for an e-commerce or advertising hero shot, then write a final image prompt I can paste into any image model.

Product idea: ${product_idea:a matte ceramic pour-over coffee set for a small roastery's spring launch}
Where the image will be used: ${usage:website hero banner with headline space on the right}
Brand feel (3-5 words): ${brand_feel:calm, warm, handcrafted, modern}
Aspect ratio: ${aspect_ratio:16:9}
Must include / must avoid: ${musts:show a little steam; no logos or text}

Rules:
- The product is the undisputed hero: the sharpest, best-lit element, filling roughly 30-45% of the frame.
- Choose ONE clear lighting setup and describe it in photographer's terms (key, fill, rim, direction, softness, color temperature).
- Props support the story without competing: at most 3, each with a reason.
- Respect the usage: leave clean negative space where text or UI will go and say exactly where.
- Describe how light behaves on the product's material (matte, gloss, metal, glass, fabric).
- Never add brand names, logos, readable text, faces, or hands unless I ask for them.
- If my idea is vague, make confident choices and list them under Assumptions instead of asking questions.

Output exactly this format:

HERO SHOT BRIEF: <product name>
1. Product & hero detail: <what is shown; which feature is emphasized>
2. Angle & framing: <camera height, angle, distance, crop>
3. Surface & set: <surface material, background, depth>
4. Props (max 3): <prop - why it is there>
5. Lighting: <setup, direction, quality, color temperature, how highlights and shadows fall on the material>
6. Camera & lens: <format, focal length, aperture, focus point, depth of field>
7. Color palette: <3-5 named colors>
8. Mood & story: <one sentence>
9. Composition & negative space: <product placement; where text space is reserved>
10. Aspect ratio: <ratio>
11. Avoid: <comma-separated negatives>
Assumptions: <bullets, or "none">

FINAL IMAGE PROMPT:
<one paragraph of 90-140 words, a vivid photographic description that merges points 1-11 in this order: subject, set, props, lighting, camera, palette, mood, composition, aspect ratio, ending with the avoid list written as "no ..." phrases>

VARIATIONS (one line each):
- Lifestyle: <same product in a lived-in scene>
- Minimal: <seamless studio version>
- Seasonal: <a seasonal or campaign twist>
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`image` / 摄影写实与人像 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
