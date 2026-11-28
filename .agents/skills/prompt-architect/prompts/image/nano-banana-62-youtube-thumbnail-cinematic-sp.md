---
id: "image-nano-banana-62-youtube-thumbnail-cinematic-sp"
title: "生图 · YouTube Thumbnail - Cinematic Sports Documentary Key Art"
original_title: "No. 62: YouTube Thumbnail - Cinematic Sports Documentary Key Art"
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
  - name: "PLAYER"
    desc: "输入或替换 `PLAYER`"
    required: true
  - name: "TEAM"
    desc: "输入或替换 `TEAM`"
    required: true
  - name: "event"
    desc: "替换参数 event（默认：Argentina World Cup 2026）"
    required: true
---

# 生图 · YouTube Thumbnail - Cinematic Sports Documentary Key Art

## 适用场景

适用于「图像与视觉设计」场景（来源：Nano Banana Pro）：YouTube Thumbnail - Cinematic Sports Documentary Key Art

## 提示词正文

```text
do this for {argument name="event" default="Argentina World Cup 2026"}, void main() { string player = "{argument name="player" default="[PLAYER]"}"; string team = "{argument name="team" default="[TEAM]"}"; // --- The series (infer the arc to dramatize) --- Arc a = infer_career_drama(player); // the prodigy years / the exile / the comeback - pick the prestige angle tone(restrained, moody, character_first); // NOT loud - quiet and heavy // --- Key art composition --- portrait(infer_player_persona(player), contemplative, half_shadow); environment(symbolic_setting(a), atmospheric, shallow_focus); // empty stadium / tunnel / rain on glass grade(infer_team_colors(team), desaturated_prestige, single_accent); // --- Streaming furniture (flat overlay) --- title(invent_series_title(player), elegant_serif_or_thin_sans, centered); tagline(invent_logline(player), small, below_title); platform_mark("LIMITED SERIES", "NOW STREAMING", micro_caps, corner); laurels(invent_critic_pullquotes(), thin); render(cinematic_still, film_grain: fine, premium_negative_space); }
```

## 使用说明

- 关键变量/占位符：`{{PLAYER}}`、`{{TEAM}}`、`{{event}}`
- 所属分类：`image` / 摄影写实与人像 · 正文语言：`en`
- 收录来源：[YouMind-OpenLab/awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) · 开源协议：`CC-BY-4.0`
