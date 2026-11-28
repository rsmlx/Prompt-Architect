---
id: "writing-rewrite-and-polish"
title: "文本润色与结构改写"
original_title: "文本润色与结构改写"
category: "writing"
subcategory: "润色改写与纠错"
lang: "zh"
tags: ["写作与文本改写", "writing", "润色改写与纠错", "写作改写", "写作", "润色", "改写", "排版", "rewrite", "polish"]
model: "通用"
source: "promptbetter (built-in)"
source_url: ""
license: "Apache-2.0"
original_category: "writing"
variables:
  - name: "source_text"
    desc: "原始文本或草稿素材"
    required: true
  - name: "audience"
    desc: "目标读者或发布渠道"
    required: true
  - name: "tone"
    desc: "期望语气与风格（如专业简洁、亲切自然）"
    required: false
  - name: "constraints"
    desc: "篇幅、必含信息或格式限制"
    required: false
---

# 文本润色与结构改写

## 适用场景

需要在保留原文核心事实的前提下，针对指定读者与发布渠道进行结构重组、语言润色或篇幅压缩。

## 提示词正文

```text
请将下方原始文本改写并润色为面向「{{audience}}」的成稿。

要求：
1. 严格保留原文中的全部核心事实、数据与关键结论，不得擅自编造未提供的内容；若缺少必要信息（如日期、链接或负责人），请用 [待补充] 明确标出。
2. 按信息重要度重新组织段落与小标题，确保逻辑连贯、表达自然。
3. 语气风格：{{tone}}（若未指定，默认使用清晰、克制、专业的书面表达）。
4. 其他限制：{{constraints}}（若无额外限制，保持紧凑精炼即可）。
5. 直接输出可直接发布或发送的最终文本，不要额外附带修改说明。

原始文本：
{{source_text}}
```

## 使用说明

- 关键变量/占位符：`{{source_text}}`、`{{audience}}`、`{{tone}}`、`{{constraints}}`
- 所属分类：`writing` / 润色改写与纠错 · 正文语言：`zh`
- 收录来源：promptbetter (built-in) · 开源协议：`Apache-2.0`
