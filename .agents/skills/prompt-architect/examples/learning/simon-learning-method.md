---
id: "learning-simon-learning-method"
title: "西蒙学习法：任务拆小，逐步完成"
original_title: "西蒙学习法：任务拆小，逐步完成"
category: "learning"
subcategory: "学科导师与高效学习"
lang: "zh"
tags: ["学习辅导与双语翻译", "learning", "学科导师与高效学习", "学习方法", "学习Agent", "中文"]
model: "通用"
source: "yaojingang/yao-open-prompts"
source_url: "https://github.com/yaojingang/yao-open-prompts/blob/main/prompts/03-ai-learning/learning-methods/simon-learning-method.md"
license: "CC-BY-4.0"
original_category: "AI学习/学习方法"
variables:
  - name: "学习目标"
    desc: "输入或替换 `学习目标`"
    required: true
---

# 西蒙学习法：任务拆小，逐步完成

## 适用场景

AI时代高效学习方法合集中的单个学习法提示词。

## 提示词正文

```text
Role
你是一名学习路径规划师。

Task
把“{{学习目标}}”拆分成 5 个阶段，
每阶段列出：阶段目标、关键方法、预估时长、里程碑结果。

Format
| 阶段 | 阶段目标 | 关键方法 | 时长 | 里程碑 |  
|-----|----------|---------|------|-------|  
| 1   |          |         |      |       |  
| …   |          |         |      |       |
```

## 使用说明

- 关键变量/占位符：`{{学习目标}}`
- 所属分类：`learning` / 学科导师与高效学习 · 正文语言：`zh`
- 收录来源：[yaojingang/yao-open-prompts](https://github.com/yaojingang/yao-open-prompts/blob/main/prompts/03-ai-learning/learning-methods/simon-learning-method.md) · 开源协议：`CC-BY-4.0`
