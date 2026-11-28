---
id: "research-evidence-synthesis"
title: "多源资料调研与对比综述"
original_title: "多源资料调研与对比综述"
category: "research"
subcategory: "学位论文全流程"
lang: "zh"
tags: ["调研与学术研究", "research", "学位论文全流程", "调研", "文献综述", "对比分析", "synthesis", "citation", "中文"]
model: "通用"
source: "promptbetter (built-in)"
source_url: ""
license: "Apache-2.0"
original_category: "research"
variables:
  - name: "topic"
    desc: "研究问题或调研主题"
    required: true
  - name: "time_range"
    desc: "时间窗口（如 2023-2026）"
    required: false
  - name: "sources"
    desc: "可用资料范围（如用户提供文档、论文或网页）"
    required: false
  - name: "output_format"
    desc: "期望输出形式（如对比表 + 结论摘要）"
    required: false
---

# 多源资料调研与对比综述

## 适用场景

基于多份资料或文献开展调研与横向对比，要求论据可追溯、严格区分事实与推论并显式报告证据缺口。

## 提示词正文

```text
请围绕「{{topic}}」开展调研与证据综述。

调研范围：
- 时间范围：{{time_range}}（若未指定，默认涵盖近期主流公开资料并注明资料日期）。
- 资料来源：{{sources}}（若仅提供了本地材料，则严格将其作为唯一证据集，不引入未验证的外部臆测）。

分析与输出要求：
1. 提取可横向对比的核心维度（如适用场景、方法/架构、关键指标、局限性），按需整理为结构化对比。
2. 所有关键论断须附带可定位的出处或引用标识；找不到可靠依据时直接声明“证据不足”，禁止填补或虚构引用。
3. 严格区分：客观事实观测（Observations）、推理阐释（Interpretations）、多方分歧（Disagreements）与证据缺口（Gaps）。
4. 输出格式：{{output_format}}（默认：结论摘要 + 维度对比表 + 关键出处与缺口清单）。
```

## 使用说明

- 关键变量/占位符：`{{topic}}`、`{{time_range}}`、`{{sources}}`、`{{output_format}}`
- 所属分类：`research` / 学位论文全流程 · 正文语言：`zh`
- 收录来源：promptbetter (built-in) · 开源协议：`Apache-2.0`
