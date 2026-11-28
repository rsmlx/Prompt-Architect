---
id: "video-shot-sequence"
title: "分镜脚本与视频生成提示词"
original_title: "分镜脚本与视频生成提示词"
category: "video"
subcategory: "分镜脚本与商业短片"
lang: "zh"
tags: ["视频与分镜脚本", "video", "分镜脚本与商业短片", "视频", "分镜", "脚本", "运镜", "storyboard", "Sora", "中文"]
model: "通用"
source: "promptbetter (built-in)"
source_url: ""
license: "Apache-2.0"
original_category: "video"
variables:
  - name: "story"
    desc: "核心剧情、产品展示主线或镜头目标"
    required: true
  - name: "duration"
    desc: "总时长（如 15s）"
    required: true
  - name: "visual_anchor"
    desc: "贯穿全片的视觉锚点（主角、道具、场景或色调）"
    required: false
  - name: "aspect_ratio"
    desc: "画幅比例（如 16:9 或 9:16）"
    required: false
  - name: "audio_notes"
    desc: "配音、对白、环境音或静音要求"
    required: false
---

# 分镜脚本与视频生成提示词

## 适用场景

用于生成包含严格时间轴、视觉连续性锚点、景别与运镜设计的视频生成提示词或短视频分镜脚本。

## 提示词正文

```text
请围绕「{{story}}」设计总时长为 {{duration}} 的视频分镜与提示词。

全局设定：
- 视觉锚点：{{visual_anchor}}（确保贯穿各镜头的主体外观、服饰/道具与光线色调一致）。
- 画幅比例：{{aspect_ratio}}（默认 16:9）。
- 声音设计：{{audio_notes}}（明确环境音、音乐节奏、旁白或保留静音）。

分镜时间轴要求：
1. 按时间顺序拆分镜头（如 Shot 1 [0s-5s]、Shot 2 [5s-10s]...），各镜头时长相加必须严格等于 {{duration}}。
2. 每个镜头写明：景别与构图、主体动作、运镜方式（如推/拉/摇/移/跟拍或固定机位），以及与相邻镜头的视觉衔接方式。
3. 确保每个镜头内的动作复杂度与可用秒数相匹配，避免信息过载或主体跨镜跳变。
```

## 使用说明

- 关键变量/占位符：`{{story}}`、`{{duration}}`、`{{visual_anchor}}`、`{{aspect_ratio}}`、`{{audio_notes}}`
- 所属分类：`video` / 分镜脚本与商业短片 · 正文语言：`zh`
- 收录来源：promptbetter (built-in) · 开源协议：`Apache-2.0`
