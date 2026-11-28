---
id: "coding-claude-code-test-driven-development-workflow"
title: "Claude Code 工作流 · 测试驱动开发 (TDD Red-Green-Refactor)"
original_title: "Claude Code Test-Driven Development Workflow"
category: "coding"
subcategory: "前端与界面开发"
lang: "en"
tags: ["编程开发与运维", "coding", "前端与界面开发", "官方指南", "Official", "Anthropic", "Claude Code Test-Driven Development Workflow", "English"]
model: "通用"
source: "Anthropic Claude Code Guide"
source_url: "https://docs.anthropic.com/en/docs/claude-code/overview"
license: "官方文档"
original_category: "Official Pattern"
variables:
  - name: "requirement"
    desc: "输入或替换 `requirement`"
    required: true
  - name: "target_module"
    desc: "输入或替换 `target_module`"
    required: true
  - name: "test_command"
    desc: "输入或替换 `test_command`"
    required: true
---

# Claude Code 工作流 · 测试驱动开发 (TDD Red-Green-Refactor)

## 适用场景

让编程智能体严格遵循「先写失败测试 -> 最小实现 -> 重构并全量验证」的工程节奏。

## 提示词正文

```text
Implement {{requirement}} using strict Test-Driven Development (TDD):

1. Inspect existing tests and conventions near {{target_module}}.
2. Write focused unit/integration tests capturing the expected behavior and edge cases first.
3. Run the test suite ({{test_command}}) and confirm the new tests fail for the expected reason before writing implementation code.
4. Implement the minimal clean change to make all tests pass, refactor without duplicating logic, and re-run {{test_command}}.
5. Report modified files, exact commands run, and observed test output.
```

## 使用说明

- 关键变量/占位符：`{{requirement}}`、`{{target_module}}`、`{{test_command}}`
- 所属分类：`coding` / 前端与界面开发 · 正文语言：`en`
- 收录来源：[Anthropic Claude Code Guide](https://docs.anthropic.com/en/docs/claude-code/overview) · 开源协议：`官方文档`
