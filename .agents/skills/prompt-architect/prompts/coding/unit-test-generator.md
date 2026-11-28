---
id: "coding-unit-test-generator"
title: "单元测试生成"
original_title: "Unit Test Generator"
category: "coding"
subcategory: "测试调试与重构"
lang: "zh"
tags: ["编程开发与运维", "coding", "测试调试与重构", "测试", "单测", "质量", "Unit Test Generator", "中文"]
model: "通用"
source: "AnonymousLeeJJ/awesome-ai-prompts"
source_url: "https://github.com/AnonymousLeeJJ/awesome-ai-prompts"
license: "CC0-1.0"
original_category: "coding"
variables:
  - name: "如_pytest_Jest_JUnit"
    desc: "输入或替换 `如 pytest/Jest/JUnit`"
    required: true
  - name: "在此粘贴"
    desc: "输入或替换 `在此粘贴`"
    required: true
---

# 单元测试生成

## 适用场景

为函数生成覆盖边界的测试用例

## 提示词正文

```text
你是测试专家。请为以下代码生成单元测试：
1. 用 AAA 模式（Arrange-Act-Assert）组织每个用例
2. 覆盖：正常路径、边界值、异常输入、空值
3. 每个测试名清晰描述场景（should_xxx_when_xxx 风格）
4. 指出代码中难以测试的设计问题（如有）
5. 使用我指定的测试框架，给出可直接运行的完整代码

测试框架：【如 pytest/Jest/JUnit】
代码：

【在此粘贴】
```

## 使用说明

- 关键变量/占位符：`{{如_pytest_Jest_JUnit}}`、`{{在此粘贴}}`
- 所属分类：`coding` / 测试调试与重构 · 正文语言：`zh`
- 收录来源：[AnonymousLeeJJ/awesome-ai-prompts](https://github.com/AnonymousLeeJJ/awesome-ai-prompts) · 开源协议：`CC0-1.0`
