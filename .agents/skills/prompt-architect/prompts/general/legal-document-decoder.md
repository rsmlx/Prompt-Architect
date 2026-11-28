---
id: "general-legal-document-decoder"
title: "法律文书通俗解读"
original_title: "Legal Document Decoder"
category: "general"
lang: "zh"
tags: ["通用角色与待细分", "general", "法律", "合同", "风险", "Legal Document Decoder", "中文"]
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
- 正文语言：`zh`（保留原始语言正文以保证最佳指令遵循度；如需改写为中文/英文，可要求智能体按需转换）。
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
