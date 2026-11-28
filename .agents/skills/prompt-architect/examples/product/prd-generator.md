---
id: "product-prd-generator"
title: "产品需求文档生成"
original_title: "PRD Generator"
category: "product"
subcategory: "产品需求与项目管理"
lang: "zh"
tags: ["产品管理与效率办公", "product", "产品需求与项目管理", "PRD", "产品", "需求", "PRD Generator", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "business"
variables:
  - name: "填写"
    desc: "输入或替换 `填写`"
    required: true
---

# 产品需求文档生成

## 适用场景

把一句话需求变成完整 PRD

## 提示词正文

```text
你是资深产品经理。请把我的想法变成 PRD：
1. 需求背景：解决谁的什么问题，为什么是现在
2. 用户故事：3 个核心场景的「作为…我希望…以便…」
3. 功能清单：P0/P1/P2 优先级表格
4. 核心流程：主流程 + 异常流程的文字描述
5. 验收标准：每个 P0 功能的可测试验收条件
6. 边界情况和权限说明

我的想法：【填写】
```

## 使用说明

- 关键变量/占位符：`{{填写}}`
- 所属分类：`product` / 产品需求与项目管理 · 正文语言：`zh`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
