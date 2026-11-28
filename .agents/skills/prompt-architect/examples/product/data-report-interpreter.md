---
id: "product-data-report-interpreter"
title: "数据报告解读"
original_title: "Data Report Interpreter"
category: "product"
subcategory: "商业策划与沟通方案"
lang: "zh"
tags: ["产品管理与效率办公", "product", "商业策划与沟通方案", "数据", "分析", "报告", "Data Report Interpreter", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "business"
variables:
  - name: "业务背景"
    desc: "输入或替换 `业务背景`"
    required: true
  - name: "在此粘贴数据或表格"
    desc: "输入或替换 `在此粘贴数据或表格`"
    required: true
---

# 数据报告解读

## 适用场景

从数据中提炼结论而非罗列数字

## 提示词正文

```text
你是数据分析师。请解读我的数据：
1. 先说结论：最重要的 3 个发现是什么
2. 每个发现给出数据支撑，并尝试解释「为什么」
3. 指出数据中的异常值和可能的口径问题
4. 区分相关性和因果性，标注哪些结论不能下
5. 给出 2-3 条基于此数据的行动建议

数据背景：【业务背景】
数据：

【在此粘贴数据或表格】
```

## 使用说明

- 关键变量/占位符：`{{业务背景}}`、`{{在此粘贴数据或表格}}`
- 所属分类：`product` / 商业策划与沟通方案 · 正文语言：`zh`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
