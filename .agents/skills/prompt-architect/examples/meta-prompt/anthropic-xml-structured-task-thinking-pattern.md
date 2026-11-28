---
id: "meta-prompt-anthropic-xml-structured-task-thinking-pattern"
title: "Anthropic 官方模板 · XML 结构化任务与思考标签"
original_title: "Anthropic XML-Structured Task & Thinking Pattern"
category: "meta-prompt"
subcategory: "LangGPT 结构化框架"
lang: "en"
tags: ["元提示词与提示工程", "meta-prompt", "LangGPT 结构化框架", "官方指南", "Official", "Anthropic", "Anthropic XML-Structured Task & Thinking Pattern", "English"]
model: "通用"
source: "Anthropic Prompting Guide"
source_url: "https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags"
license: "官方文档"
original_category: "Official Pattern"
variables:
  - name: "domain_role"
    desc: "输入或替换 `domain_role`"
    required: true
  - name: "background_context"
    desc: "输入或替换 `background_context`"
    required: true
  - name: "constraints"
    desc: "输入或替换 `constraints`"
    required: true
  - name: "user_input"
    desc: "输入或替换 `user_input`"
    required: true
  - name: "output_format"
    desc: "输入或替换 `output_format`"
    required: true
---

# Anthropic 官方模板 · XML 结构化任务与思考标签

## 适用场景

使用 XML 标签清晰隔离上下文、指令、示例与输出格式，并引导模型先推理再作答（适合 Claude 及长上下文模型）。

## 提示词正文

```text
<role>
You are an expert {{domain_role}}.
</role>

<context>
{{background_context}}
</context>

<instructions>
1. Analyze the provided input carefully against the criteria below.
2. Think step by step inside <thinking> tags before producing your final answer.
3. If required facts are missing from <context>, explicitly state what is missing instead of guessing.
</instructions>

<constraints>
{{constraints}}
</constraints>

<input>
{{user_input}}
</input>

<output_format>
Return the verified final answer inside <answer> tags using {{output_format}}.
</output_format>
```

## 使用说明

- 关键变量/占位符：`{{domain_role}}`、`{{background_context}}`、`{{constraints}}`、`{{user_input}}`、`{{output_format}}`
- 所属分类：`meta-prompt` / LangGPT 结构化框架 · 正文语言：`en`
- 收录来源：[Anthropic Prompting Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/use-xml-tags) · 开源协议：`官方文档`
