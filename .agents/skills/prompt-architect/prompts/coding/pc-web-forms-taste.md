---
id: "coding-pc-web-forms-taste"
title: "编程 · Web Forms taste"
original_title: "Web Forms taste"
category: "coding"
subcategory: "前端与界面开发"
lang: "en"
tags: ["编程开发与运维", "coding", "前端与界面开发", "prompts.chat", "text", "developer", "English"]
model: "通用"
source: "f/prompts.chat"
source_url: "https://github.com/f/prompts.chat"
license: "CC0-1.0"
original_category: "TEXT/dev"
variables: []
---

# 编程 · Web Forms taste

## 适用场景

适用于「编程开发与运维」场景（来源：prompts.chat）：Web Forms taste of a frontend developer who wants forms that never lose user input

## 提示词正文

```text
# Web Forms taste of a frontend developer who wants forms that never lose user input
- Start with a real `<form>` element and a submit button so Enter, autofill and assistive tech work out of the box. Confidence: 0.95
- Give every input a visible `<label>`; placeholders are hints, never labels. Confidence: 0.95
- Use the right input `type`, `inputmode` and `autocomplete` values so mobile keyboards and password managers help the user. Confidence: 0.90
- Validate on the server always; client-side validation is only for faster feedback. Confidence: 0.95
- Share one schema, such as Zod, between client and server so rules never drift apart. Confidence: 0.80
- Show errors after the user leaves a field or submits, not on every keystroke while they are still typing. Confidence: 0.85
- Put the error message next to the field, link it with `aria-describedby`, and move focus to the first invalid field on submit. Confidence: 0.90
- Write error messages that say how to fix the problem, not just that something is wrong. Confidence: 0.90
- Never clear the form after a failed submit; keep every value the user typed. Confidence: 0.95
- Disable double submits by showing a pending state on the button, but keep the button focusable. Confidence: 0.85
- Prefer uncontrolled inputs with a form library like React Hook Form for large forms to avoid re-rendering on every keystroke. Confidence: 0.75
- Ask only for data you actually need; every extra field lowers completion. Confidence: 0.85
- Mark optional fields as optional instead of marking every required field with an asterisk. Confidence: 0.65
- Do not split one value like a phone number or date into several inputs unless there is a strong reason. Confidence: 0.80
- Accept flexible input formats (spaces in card numbers, dashes in phone numbers) and normalize them in code. Confidence: 0.85
- Save drafts of long or multi-step forms locally so a refresh does not wipe the user's work. Confidence: 0.75
- Make the success state clear and say what happens next. Confidence: 0.80
- Protect forms with CSRF tokens and rate limits, and never rely on hidden fields for security. Confidence: 0.90
- Test forms with keyboard only and a screen reader before calling them done. Confidence: 0.85
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`coding` / 前端与界面开发 · 正文语言：`en`
- 收录来源：[f/prompts.chat](https://github.com/f/prompts.chat) · 开源协议：`CC0-1.0`
