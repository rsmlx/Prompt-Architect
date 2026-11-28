---
id: "image-visual-brief"
title: "结构化生图提示词模板"
original_title: "结构化生图提示词模板"
category: "image"
subcategory: "摄影写实与人像"
lang: "en"
tags: ["图像与视觉设计", "image", "摄影写实与人像", "图像与视觉生成", "生图", "绘图", "视觉设计", "海报", "Midjourney", "photography"]
model: "通用"
source: "promptbetter (built-in)"
source_url: ""
license: "Apache-2.0"
original_category: "image"
variables:
  - name: "subject"
    desc: "画面核心主体与动作状态"
    required: true
  - name: "purpose"
    desc: "图片用途与版面场景（如封面主图、产品展示）"
    required: true
  - name: "style"
    desc: "媒介与视觉风格（如胶片摄影、3D 渲染、极简扁平）"
    required: false
  - name: "aspect_ratio"
    desc: "画幅比例（如 16:9、3:4、1:1）"
    required: false
  - name: "composition_notes"
    desc: "构图、留白或文字位置要求"
    required: false
---

# 结构化生图提示词模板

## 适用场景

将零散想法快速组织成画面主体、构图空间、光影色彩与媒介风格协调一致的自然语言生图提示词。

## 提示词正文

```text
Create a single cohesive visual for {{purpose}}, featuring {{subject}}.
Setting & Composition: Place the main subject clearly as the focal point with balanced depth and framing; {{composition_notes}} (leave clean negative space if text overlay is needed).
Lighting & Color: Use purposeful lighting that defines form and mood, paired with a harmonious color palette suited to the scene.
Style & Medium: {{style}} (default to crisp editorial photography with natural textures and realistic materials).
Aspect Ratio & Constraints: {{aspect_ratio}} (default 16:9); describe all elements visually in natural language and avoid conflicting styles or unwanted clutter.
```

## 使用说明

- 关键变量/占位符：`{{subject}}`、`{{purpose}}`、`{{style}}`、`{{aspect_ratio}}`、`{{composition_notes}}`
- 所属分类：`image` / 摄影写实与人像 · 正文语言：`en`
- 收录来源：promptbetter (built-in) · 开源协议：`Apache-2.0`
