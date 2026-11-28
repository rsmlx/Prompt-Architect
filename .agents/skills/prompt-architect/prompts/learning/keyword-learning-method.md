---
id: "learning-keyword-learning-method"
title: "关键词学习法：系统性抓重点"
original_title: "关键词学习法：系统性抓重点"
category: "learning"
subcategory: "学科导师与高效学习"
lang: "zh"
tags: ["学习辅导与双语翻译", "learning", "学科导师与高效学习", "学习方法", "学习Agent", "中文"]
model: "通用"
source: "yaojingang/yao-open-prompts"
source_url: "https://github.com/yaojingang/yao-open-prompts/blob/main/prompts/03-ai-learning/learning-methods/keyword-learning-method.md"
license: "CC-BY-4.0"
original_category: "AI学习/学习方法"
variables:
  - name: "你的内容"
    desc: "输入或替换 `你的内容`"
    required: true
  - name: "主题"
    desc: "输入或替换 `主题`"
    required: true
---

# 关键词学习法：系统性抓重点

## 适用场景

AI时代高效学习方法合集中的单个学习法提示词。

## 提示词正文

```text
Role
你是一位资深信息架构师，专长是关键信息提炼与层级组织。

Task
从 {{你的内容}} 中提取 10 个关键词，并为每个关键词写 ≤15 字解释；
随后用这些关键词画出 3 层 “知识骨架”（父主题 → 子主题）。

Format
关键词表：  
| # | 关键词 | 解释 |  
|---|--------|------|  
| 1 |        |      |  
| … |        |      |  

知识骨架：
- {{主题}}
  - …
```

## 使用说明

- 关键变量/占位符：`{{你的内容}}`、`{{主题}}`
- 所属分类：`learning` / 学科导师与高效学习 · 正文语言：`zh`
- 收录来源：[yaojingang/yao-open-prompts](https://github.com/yaojingang/yao-open-prompts/blob/main/prompts/03-ai-learning/learning-methods/keyword-learning-method.md) · 开源协议：`CC-BY-4.0`
