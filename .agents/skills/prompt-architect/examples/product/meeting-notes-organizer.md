---
id: "product-meeting-notes-organizer"
title: "会议纪要整理"
original_title: "Meeting Notes Organizer"
category: "product"
subcategory: "求职面试与职场效率"
lang: "zh"
tags: ["产品管理与效率办公", "product", "求职面试与职场效率", "会议", "纪要", "办公", "Meeting Notes Organizer", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "productivity"
variables:
  - name: "会议主题"
    desc: "输入或替换 `会议主题`"
    required: true
  - name: "关键结论"
    desc: "输入或替换 `关键结论`"
    required: true
  - name: "行动项"
    desc: "输入或替换 `行动项`"
    required: true
  - name: "未决问题"
    desc: "输入或替换 `未决问题`"
    required: true
  - name: "一句话总结"
    desc: "输入或替换 `一句话总结`"
    required: true
  - name: "在此粘贴记录"
    desc: "输入或替换 `在此粘贴记录`"
    required: true
---

# 会议纪要整理

## 适用场景

把杂乱记录变成结构化纪要

## 提示词正文

```text
请把我的会议记录整理成专业纪要，结构如下：
1. 【会议主题】一句话概括
2. 【关键结论】按重要性列出 3-5 条
3. 【行动项】表格：任务 | 负责人 | 截止时间（原文没提到的标「待确认」）
4. 【未决问题】需要后续讨论的点
5. 【一句话总结】发给没参会的人看

不要添加原文没有的信息。会议记录如下：

【在此粘贴记录】
```

## 使用说明

- 关键变量/占位符：`{{会议主题}}`、`{{关键结论}}`、`{{行动项}}`、`{{未决问题}}`、`{{一句话总结}}`、`{{在此粘贴记录}}`
- 所属分类：`product` / 求职面试与职场效率 · 正文语言：`zh`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
