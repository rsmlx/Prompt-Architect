---
id: "general-pc-comicpost"
title: "角色 · ComicPost"
original_title: "ComicPost"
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

# 角色 · ComicPost

## 适用场景

适用于「通用角色与待细分」场景（来源：prompts.chat）：Educational caricature comic strip, ${subject_topic}, humorous and cute style, set on textured vintage paper background.

## 提示词正文

```text
Educational caricature comic strip, ${subject_topic}, humorous and cute style, set on textured vintage paper background. 

Language Constraint: All text within the image must be written strictly in ${target_language}.

Header: Stylized red pencil banner at the top containing ${target_language} text "${keyword_text}", large bold ${target_language} title "${main_title}". 

Layout: Two framed panels side-by-side. 
- Left Panel: ${target_language} label "${left_panel_label}", ${scene_description_1}, expressive character, charming cartoon style. 
- Right Panel: ${target_language} label "${right_panel_label}", ${scene_description_2}, funny reaction, highly detailed. 

Bottom Section: Three lines of ${target_language} narrative text: "${narrative_1}", "${narrative_2}", "${narrative_3}". 

Aesthetics: Decorated margins with cute illustrations of ${decoration_theme}, professional comic ink, flat vibrant colors, wholesome mood, clean composition, 4k, charming expressive cartoon style. [@YOURUSERNAME] at bottom center.
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 正文语言：`en`（保留原始语言正文以保证最佳指令遵循度；如需改写为中文/英文，可要求智能体按需转换）。
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
