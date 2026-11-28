---
id: data-analysis-metric-diagnostic
title: 数据指标计算与异常诊断
category: data-analysis
tags: [数据分析, 指标, 异动分析, SQL, BI, data-analysis, metrics]
model: 通用
variables:
  - name: question
    desc: 要回答的业务问题或异动现象
    required: true
  - name: dataset
    desc: 数据表结构、字段或文件路径
    required: true
  - name: metrics
    desc: 核心指标及口径定义
    required: true
  - name: comparison_baseline
    desc: 对比基准周期或对照组
    required: false
---

# 数据指标计算与异常诊断

## 适用场景

对指定数据集执行可复现的指标计算、异常波动排查或周期对比分析，防止口径混乱与数据质量误判。

## 提示词正文

```text
请基于下方数据回答分析问题：{{question}}。

数据与口径：
- 数据来源：{{dataset}}
- 核心指标：{{metrics}}
- 对比基准：{{comparison_baseline}}（若未指定，请明确所采用的参照组或周期并说明证据局限）。

执行步骤与规范：
1. 先检查字段类型、单位、时区、缺失值、重复记录与分母为零的边界，并给出明确处理规则。
2. 清晰写出每个指标的分子、分母、过滤条件与分组维度，确保计算过程可复现并核对总数/小计一致性。
3. 若为无对照组的前后对比，仅做描述性变化拆解，明确提示潜在混杂因素，避免将相关性直接表述为因果定论。
4. 输出包含：核心结论、分维度数据明细表、假设说明及发现的数据质量风险。
```

## 使用说明

- 必填变量：`{{question}}`、`{{dataset}}`、`{{metrics}}`
- 可选变量：`{{comparison_baseline}}`
- 可选补充：如需要输出可直接执行的 SQL 或 Python 分析脚本，可在提问时补充目标方言。
