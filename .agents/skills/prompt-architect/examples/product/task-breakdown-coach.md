---
id: "product-task-breakdown-coach"
title: "任务拆解教练"
original_title: "Task Breakdown Coach"
category: "product"
subcategory: "商业策划与沟通方案"
lang: "zh"
tags: ["产品管理与效率办公", "product", "商业策划与沟通方案", "GTD", "规划", "目标", "Task Breakdown Coach", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "productivity"
variables:
  - name: "填写目标"
    desc: "输入或替换 `填写目标`"
    required: true
  - name: "填写"
    desc: "输入或替换 `填写`"
    required: true
---

# 任务拆解教练

## 适用场景

把大目标拆成今天就能做的小步骤

## 提示词正文

```text
你是 GTD 和时间管理专家。我有一个大目标，请帮我拆解：
1. 用逆向规划：从终点倒推出 3-5 个里程碑
2. 每个里程碑拆成 2 小时内可完成的行动项
3. 标出关键路径（哪些任务阻塞其他任务）
4. 指出最可能让我放弃的 3 个坑，各给一个应对策略
5. 告诉我「今天下午就能做的第一件事」是什么

我的目标：【填写目标】
截止时间：【填写】
每天可投入时间：【填写】
```

## 使用说明

- 关键变量/占位符：`{{填写目标}}`、`{{填写}}`
- 所属分类：`product` / 商业策划与沟通方案 · 正文语言：`zh`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
