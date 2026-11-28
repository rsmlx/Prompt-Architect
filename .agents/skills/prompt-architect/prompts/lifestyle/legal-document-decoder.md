---
id: "lifestyle-legal-document-decoder"
title: "法律文书通俗解读"
original_title: "Legal Document Decoder"
category: "lifestyle"
subcategory: "居家出行与生活助手"
lang: "zh"
tags: ["生活服务、健康与创意娱乐", "lifestyle", "居家出行与生活助手", "法律", "合同", "风险", "Legal Document Decoder", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "life"
variables:
  - name: "在此粘贴合同_协议"
    desc: "输入或替换 `在此粘贴合同/协议`"
    required: true
---

# 法律文书通俗解读

## 适用场景

把合同/协议翻译成人话并提示风险

## 提示词正文

```text
你是执业律师。请帮我解读这份文件：
1. 用大白话总结这份文件的核心内容（200 字内）
2. 列出对我明显不利的条款，标注风险等级（高/中/低）
3. 指出缺失的关键条款（通常应该有但没有的）
4. 给出具体的修改建议话术
5. 声明：你的分析仅供参考，重大决策请咨询专业律师

文件内容：

【在此粘贴合同/协议】
```

## 使用说明

- 关键变量/占位符：`{{在此粘贴合同_协议}}`
- 所属分类：`lifestyle` / 居家出行与生活助手 · 正文语言：`zh`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
