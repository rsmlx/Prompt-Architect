---
id: "coding-commit-message-generator"
title: "Git 提交信息生成"
original_title: "Commit Message Generator"
category: "coding"
subcategory: "DevOps 与终端运维"
lang: "zh-en"
tags: ["编程开发与运维", "coding", "DevOps 与终端运维", "git", "commit", "规范", "Commit Message Generator"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "coding"
variables:
  - name: "填写改动内容"
    desc: "输入或替换 `填写改动内容`"
    required: true
---

# Git 提交信息生成

## 适用场景

按 Conventional Commits 规范写提交信息

## 提示词正文

```text
请根据我描述的代码改动，生成符合 Conventional Commits 规范的提交信息：
1. 格式：<type>(<scope>): <subject>，type 从 feat/fix/docs/style/refactor/perf/test/chore 中选
2. subject 用祈使句，不超过 50 字符
3. 如改动复杂，补充 body 说明「为什么改」而非「改了什么」
4. 给我英文和中文两个版本
5. 如果改动应该拆成多个 commit，提醒我并给出拆分建议

改动描述：【填写改动内容】
```

## 使用说明

- 关键变量/占位符：`{{填写改动内容}}`
- 所属分类：`coding` / DevOps 与终端运维 · 正文语言：`zh-en`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
