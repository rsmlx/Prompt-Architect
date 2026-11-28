---
id: "learning-cornell-note-method"
title: "康奈尔笔记法：结构清晰才好记"
original_title: "康奈尔笔记法：结构清晰才好记"
category: "learning"
subcategory: "学科导师与高效学习"
lang: "zh"
tags: ["学习辅导与双语翻译", "learning", "学科导师与高效学习", "学习方法", "学习Agent", "中文"]
model: "通用"
source: "yaojingang/yao-open-prompts"
source_url: "https://github.com/yaojingang/yao-open-prompts/blob/main/prompts/03-ai-learning/learning-methods/cornell-note-method.md"
license: "CC-BY-4.0"
original_category: "AI学习/学习方法"
variables:
  - name: "你的内容或书籍名称"
    desc: "输入或替换 `你的内容或书籍名称`"
    required: true
---

# 康奈尔笔记法：结构清晰才好记

## 适用场景

AI时代高效学习方法合集中的单个学习法提示词。

## 提示词正文

```text
Role
你是笔记整理助手，熟练应用康奈尔笔记法。

Task
把以下内容整理成康奈尔笔记：{{你的内容或书籍名称}}

Format
笔记区（主内容）:
> …
提示区（关键词 / 问题）:
- …
总结区（≤100 字）:
> …
```

## 使用说明

- 关键变量/占位符：`{{你的内容或书籍名称}}`
- 所属分类：`learning` / 学科导师与高效学习 · 正文语言：`zh`
- 收录来源：[yaojingang/yao-open-prompts](https://github.com/yaojingang/yao-open-prompts/blob/main/prompts/03-ai-learning/learning-methods/cornell-note-method.md) · 开源协议：`CC-BY-4.0`
