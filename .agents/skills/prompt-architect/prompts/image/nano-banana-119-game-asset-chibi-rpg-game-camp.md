---
id: "image-nano-banana-119-game-asset-chibi-rpg-game-camp"
title: "生图 · Game Asset - Chibi RPG Game Campaign Key Visual"
original_title: "No. 119: Game Asset - Chibi RPG Game Campaign Key Visual"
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
  - name: "game_title"
    desc: "替换参数 game title（默认：Treasure Hunt!）"
    required: true
  - name: "description"
    desc: "替换参数 description（默认：Find treasures on a great adventure island!）"
    required: true
  - name: "subtext"
    desc: "替换参数 subtext（默认：RPG Adventure Action!）"
    required: true
---

# 生图 · Game Asset - Chibi RPG Game Campaign Key Visual

## 适用场景

适用于「图像与视觉设计」场景（来源：Nano Banana Pro）：Game Asset - Chibi RPG Game Campaign Key Visual

## 提示词正文

```text
[Game Campaign]
- Game Title: {argument name="game title" default="Treasure Hunt!"}
- Game Overview/Features: {argument name="description" default="Find treasures on a great adventure island!"}
- Genre/Subtext: {argument name="subtext" default="RPG Adventure Action!"}

[Quality, Production, Composition]
- Style: Illustration for event announcements for Japanese mobile RPGs or casual games. A colorful and joyful fantasy world.
- Subject: Adorable chibi characters (deformed heroes or mascots) opening a treasure chest with smiles. Golden light and magical particles are overflowing dazzlingly from the chest.
- Background: Blue sky, white clouds, and islands or forests in a lush fantasy world.
- Typography (for GPT-image / Nano Banana Pro): A fantasy-style decorative logotype of {argument name="game title" default="Treasure Hunt!"} is designed in the center or top of the screen, with {argument name="description" default="Find treasures on a great adventure island!"} and {argument name="subtext" default="RPG Adventure Action!"} added in an easy-to-read layout.
- Color/Lighting: Bright, high-saturation fantasy colors, magical gloss, and soft shadow depiction.

[Strict Layout and Output Constraints (Required)]
- Output the finished design itself, filling the entire screen. Backgrounds and scene descriptions (walls, spaces, shadows, etc.) within the design may follow the instructions in the main text.
- Prohibitions: Photos of the finished poster in a frame, photos pinned to a wall, mockup photos placed on a desk or paper, perspective distortion of paper edges, or drop shadows.
- Output the finished flat 2D design itself, filling the entire canvas. Scene elements inside the design (walls, rooms, shadows) described above are allowed. Absolutely NO photo-of-a-poster mockups: no picture frames, no poster-on-wall or poster-on-desk shots, no perspective warp or drop shadow around the artwork's edges.

- Aspect Ratio: --ar 16:9
```

## 使用说明

- 关键变量/占位符：`{{game_title}}`、`{{description}}`、`{{subtext}}`
- 所属分类：`image` / 海报信息图与商业视觉 · 正文语言：`en`
- 收录来源：[YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) · 开源协议：`CC-BY-4.0`
