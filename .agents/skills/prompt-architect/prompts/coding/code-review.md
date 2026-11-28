---
id: "coding-code-review"
title: "代码审查（按风险分级）"
original_title: "代码审查（按风险分级）"
category: "coding"
subcategory: "代码审查与安全"
lang: "zh"
tags: ["编程开发与运维", "coding", "代码审查与安全", "编程开发", "代码审查", "code review", "PR", "bug", "安全", "架构"]
model: "通用"
source: "promptbetter (built-in)"
source_url: ""
license: "Apache-2.0"
original_category: "coding"
variables:
  - name: "scope"
    desc: "审查范围（如 PR diff、目录路径或指定文件）"
    required: true
  - name: "focus"
    desc: "重点关注维度（如正确性、边界条件、安全、性能）"
    required: false
---

# 代码审查（按风险分级）

## 适用场景

对提交变更、PR 或指定代码模块执行只读审查，按影响严重程度输出定位精确的问题与验证建议。

## 提示词正文

```text
请对「{{scope}}」执行只读代码审查。审查过程不要修改任何仓库文件。

重点关注：{{focus}}（若未指定，重点检查逻辑正确性、边界条件、异常处理、并发/安全风险及可维护性）。

输出要求：
1. 按影响严重程度从高到低排序：Critical（阻塞/严重缺陷）、Major（重要风险）、Minor（建议优化）。
2. 每条发现必须包含：文件路径与行号、问题根因与代码证据、潜在影响、具体修改建议，以及可执行的验证步骤。
3. 若某级别无问题请明确说明；若整体未发现明显缺陷，请给出简要结论并指出尚未覆盖的测试或环境盲区。
```

## 使用说明

- 关键变量/占位符：`{{scope}}`、`{{focus}}`
- 所属分类：`coding` / 代码审查与安全 · 正文语言：`zh`
- 收录来源：promptbetter (built-in) · 开源协议：`Apache-2.0`
