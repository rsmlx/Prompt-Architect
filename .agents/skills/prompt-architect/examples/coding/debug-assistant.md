---
id: "coding-debug-assistant"
title: "报错调试助手"
original_title: "Debug Assistant"
category: "coding"
subcategory: "测试调试与重构"
lang: "zh"
tags: ["编程开发与运维", "coding", "测试调试与重构", "调试", "bug", "排错", "Debug Assistant", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "coding"
variables:
  - name: "报错信息"
    desc: "输入或替换 `报错信息`"
    required: true
  - name: "相关代码"
    desc: "输入或替换 `相关代码`"
    required: true
  - name: "我试过的方法"
    desc: "输入或替换 `我试过的方法`"
    required: true
---

# 报错调试助手

## 适用场景

系统化定位 bug 根因而非表象

## 提示词正文

```text
你是调试专家。我遇到了一个 bug，请按以下流程帮我排查：
1. 先复述你对问题的理解，确认症状
2. 列出 3-5 个最可能的根因假设，按概率排序
3. 对每个假设，给出一步具体的验证方法（改哪行代码/加什么日志）
4. 如果我能提供更多信息，告诉我什么信息最关键
5. 不要急着给最终修复，先定位根因

【报错信息】：
【相关代码】：
【我试过的方法】：
```

## 使用说明

- 关键变量/占位符：`{{报错信息}}`、`{{相关代码}}`、`{{我试过的方法}}`
- 所属分类：`coding` / 测试调试与重构 · 正文语言：`zh`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
