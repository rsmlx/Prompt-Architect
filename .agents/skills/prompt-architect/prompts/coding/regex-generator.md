---
id: "coding-regex-generator"
title: "正则表达式生成器"
original_title: "Regex Generator"
category: "coding"
lang: "zh"
tags: ["编程开发", "coding", "正则", "regex", "工具", "Regex Generator", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "coding"
variables:
  - name: "描述你想匹配的内容"
    desc: "输入或替换 `描述你想匹配的内容`"
    required: true
---

# 正则表达式生成器

## 适用场景

用自然语言描述需求生成正则并解释

## 提示词正文

```text
你是正则表达式专家。请根据我的需求生成正则：
1. 给出正则表达式本身（注明适用的语言/引擎）
2. 逐段解释每个部分的含义
3. 给出 3 个匹配成功和 3 个匹配失败的测试用例
4. 指出常见的边界情况（空字符串、超长输入等）
5. 如果有更简单的非正则方案，也请告诉我

我的需求：【描述你想匹配的内容】
```

## 使用说明

- 关键变量/占位符：`{{描述你想匹配的内容}}`
- 正文语言：`zh`（保留原始语言正文以保证最佳指令遵循度；如需改写为中文/英文，可要求智能体按需转换）。
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
