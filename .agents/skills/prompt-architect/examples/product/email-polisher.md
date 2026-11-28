---
id: "product-email-polisher"
title: "邮件润色与回复"
original_title: "Email Polisher"
category: "product"
subcategory: "商业策划与沟通方案"
lang: "zh"
tags: ["产品管理与效率办公", "product", "商业策划与沟通方案", "邮件", "商务", "沟通", "Email Polisher", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "productivity"
variables:
  - name: "谁"
    desc: "输入或替换 `谁`"
    required: true
  - name: "草稿或要点"
    desc: "输入或替换 `草稿或要点`"
    required: true
---

# 邮件润色与回复

## 适用场景

把草稿变成得体专业的商务邮件

## 提示词正文

```text
请帮我处理这封邮件：
1. 先判断我的草稿语气是否合适（对收件人的身份而言），如不合适直接指出
2. 给出润色版：结构为 称呼 → 一句话来意 → 正文（分点）→ 明确的下一步 → 落款
3. 语气可选：正式 / 友好 / 坚定，默认友好
4. 控制在 150 字以内，砍掉所有客套废话
5. 给英文和中文两个版本

收件人：【谁】
我想表达：【草稿或要点】
```

## 使用说明

- 关键变量/占位符：`{{谁}}`、`{{草稿或要点}}`
- 所属分类：`product` / 商业策划与沟通方案 · 正文语言：`zh`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
