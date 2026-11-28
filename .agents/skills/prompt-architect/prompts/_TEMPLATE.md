---
id: <category>-<slug>
title: <提示词名称>
category: writing | coding | agent | multi-agent | research | data-analysis | image | video
tags: [关键词1, 关键词2, english-tag]
model: 通用
variables:
  - name: input
    desc: 输入内容说明
    required: true
---

# <提示词名称>

## 适用场景

一句话说明什么时候优先调用这条提示词。

## 提示词正文

```text
在这里写可直接复制或供智能体直接执行的提示词正文。
需要替换的内容使用 {{input}} 占位符表示。
```

## 使用说明

- 必填变量：`{{input}}`
- 可选补充：说明适用模型、输出格式或常见调整方式。
