---
id: "writing-xiaohongshu-copywriter"
title: "小红书文案生成"
original_title: "Xiaohongshu Copywriter"
category: "writing"
subcategory: "文章与通用写作"
lang: "zh"
tags: ["写作与文本改写", "writing", "文章与通用写作", "小红书", "文案", "自媒体", "Xiaohongshu Copywriter", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "writing"
variables:
  - name: "填写主题"
    desc: "输入或替换 `填写主题`"
    required: true
  - name: "填写人群"
    desc: "输入或替换 `填写人群`"
    required: true
---

# 小红书文案生成

## 适用场景

生成带 emoji 和标签的小红书笔记

## 提示词正文

```text
你是小红书头部博主，擅长写高互动笔记。请根据我给出的主题写一条笔记：
1. 标题：20 字以内，带 1-2 个 emoji，用数字或痛点开头
2. 正文：分段短小，每段配 emoji，语气像跟闺蜜聊天
3. 包含 3-5 个具体可执行的干货点
4. 结尾引导评论（提一个低门槛问题）
5. 附 8-10 个相关话题标签

主题：【填写主题】
目标人群：【填写人群】
```

## 使用说明

- 关键变量/占位符：`{{填写主题}}`、`{{填写人群}}`
- 所属分类：`writing` / 文章与通用写作 · 正文语言：`zh`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
