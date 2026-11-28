---
id: "coding-claude-code-discover-architecture-decision-recor"
title: "Claude Code 工作流 · 代码库探索与架构决策 (Discover & ADR)"
original_title: "Claude Code Discover & Architecture Decision Record"
category: "coding"
subcategory: "测试调试与重构"
lang: "en"
tags: ["编程开发与运维", "coding", "测试调试与重构", "官方指南", "Official", "Anthropic", "Claude Code Discover & Architecture Decision Record", "English"]
model: "通用"
source: "Anthropic Claude Code Guide"
source_url: "https://docs.anthropic.com/en/docs/claude-code/overview"
license: "官方文档"
original_category: "Official Pattern"
variables:
  - name: "repo_scope"
    desc: "输入或替换 `repo_scope`"
    required: true
  - name: "feature_or_problem"
    desc: "输入或替换 `feature_or_problem`"
    required: true
---

# Claude Code 工作流 · 代码库探索与架构决策 (Discover & ADR)

## 适用场景

用于接手陌生代码库或发起重大架构改动前，先只读梳理架构边界、关键路径与 ADR 决策选项。

## 提示词正文

```text
Explore the codebase in {{repo_scope}} in read-only mode before making any edits.

1. Map the entry points, data flow, and module boundaries relevant to {{feature_or_problem}}.
2. Identify existing conventions, test commands, and potential regression risks.
3. Draft a concise Architecture Decision Record (ADR) covering:
   - Context and constraints
   - 2-3 viable design options with trade-offs
   - Recommended option and concrete verification plan
Do not modify source files until the design choice is confirmed.
```

## 使用说明

- 关键变量/占位符：`{{repo_scope}}`、`{{feature_or_problem}}`
- 所属分类：`coding` / 测试调试与重构 · 正文语言：`en`
- 收录来源：[Anthropic Claude Code Guide](https://docs.anthropic.com/en/docs/claude-code/overview) · 开源协议：`官方文档`
