---
id: "product-resume-optimizer"
title: "简历优化师"
original_title: "Resume Optimizer"
category: "product"
subcategory: "求职面试与职场效率"
lang: "zh"
tags: ["产品管理与效率办公", "product", "求职面试与职场效率", "简历", "求职", "猎头", "Resume Optimizer", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "business"
variables:
  - name: "填写_JD"
    desc: "输入或替换 `填写 JD`"
    required: true
  - name: "在此粘贴"
    desc: "输入或替换 `在此粘贴`"
    required: true
---

# 简历优化师

## 适用场景

用 STAR + 数据改写简历，过 ATS

## 提示词正文

```text
你是资深猎头。请优化我的简历：
1. 每条经历用「动作 + 方法 + 量化结果」重写，砍掉职责描述只留成就
2. 对照目标岗位 JD，标出我简历里匹配和缺失的关键词（ATS 视角）
3. 指出 3 个最减分的问题（空话、时间断层、过度包装等）
4. 重写的自我评价：3 句话，每句都带证据
5. 给我修改前后的对照表

目标岗位：【填写 JD】
我的简历：

【在此粘贴】
```

## 使用说明

- 关键变量/占位符：`{{填写_JD}}`、`{{在此粘贴}}`
- 所属分类：`product` / 求职面试与职场效率 · 正文语言：`zh`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
