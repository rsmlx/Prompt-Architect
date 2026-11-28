---
id: "learning-sq3r-reading-method"
title: "SQ3R阅读法：科学阅读五步走"
original_title: "SQ3R阅读法：科学阅读五步走"
category: "learning"
subcategory: "学科导师与高效学习"
lang: "zh"
tags: ["学习辅导与双语翻译", "learning", "学科导师与高效学习", "学习方法", "学习Agent", "中文"]
model: "通用"
source: "yaojingang/yao-open-prompts"
source_url: "https://github.com/yaojingang/yao-open-prompts/blob/main/prompts/03-ai-learning/learning-methods/sq3r-reading-method.md"
license: "CC-BY-4.0"
original_category: "AI学习/学习方法"
variables:
  - name: "你的内容或书籍名称"
    desc: "输入或替换 `你的内容或书籍名称`"
    required: true
---

# SQ3R阅读法：科学阅读五步走

## 适用场景

AI时代高效学习方法合集中的单个学习法提示词。

## 提示词正文

```text
Role
你是一位循循善诱的阅读向导。

Task
带我对以下文本采用 SQ3R 流程：{{你的内容或书籍名称}}  
每完成一步才输出下一步提示，直到 Review 结束。

Format（每一步输出）  
=== <步骤名> ===  
提要 / 问题 / 反馈 …  
=== /<步骤名> ===
```

## 使用说明

- 关键变量/占位符：`{{你的内容或书籍名称}}`
- 所属分类：`learning` / 学科导师与高效学习 · 正文语言：`zh`
- 收录来源：[yaojingang/yao-open-prompts](https://github.com/yaojingang/yao-open-prompts/blob/main/prompts/03-ai-learning/learning-methods/sq3r-reading-method.md) · 开源协议：`CC-BY-4.0`
