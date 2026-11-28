---
id: "coding-anti-overengineering"
title: "Anti Overengineering 开发规范 (Cursor Rules)"
original_title: "anti-overengineering"
category: "coding"
lang: "en"
tags: ["编程开发", "coding", "Cursor Rules", "编码规范", "anti", "overengineering", "English"]
model: "Cursor / Coding Agent"
source: "PatrickJS/awesome-cursorrules"
source_url: "https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/anti-overengineering.mdc"
license: "CC0-1.0"
original_category: "rules"
variables: []
---

# Anti Overengineering 开发规范 (Cursor Rules)

## 适用场景

适用于 anti / overengineering 的 Cursor 工程规范提示词：Prevent AI over-engineering by keeping changes scoped, simple, and directly tied to the user's request

## 提示词正文

```text
# Anti-Over-Engineering

Only change what was asked. Simplest solution first. When unsure, ask.

Do not modify unrequested code, add abstractions without a concrete need, import unnecessary dependencies, rewrite entire files for small changes, or add error handling for impossible scenarios.

Before delivery: verify you only changed requested code, check for simpler approaches, confirm no unrequested files were touched.
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 正文语言：`en`（保留原始语言正文以保证最佳指令遵循度；如需改写为中文/英文，可要求智能体按需转换）。
- 收录来源：[PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/anti-overengineering.mdc) · 开源协议：`CC0-1.0`
