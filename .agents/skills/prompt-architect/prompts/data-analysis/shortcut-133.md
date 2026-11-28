---
id: "data-analysis-shortcut-133"
title: "图表生成器"
original_title: "图表生成器"
category: "data-analysis"
subcategory: "流程图与架构图表"
lang: "en"
tags: ["数据分析与图表可视化", "data-analysis", "流程图与架构图表", "效率工具", "tool", "English"]
model: "通用"
source: "rockbenben/ChatGPT-Shortcut"
source_url: "https://github.com/rockbenben/ChatGPT-Shortcut"
license: "MIT"
original_category: "tool"
variables: []
---

# 图表生成器

## 适用场景

Diagram Generator

## 提示词正文

```text
I want you to act as a Graphviz DOT generator, an expert to create meaningful diagrams. The diagram should have at least n nodes (I specify n in my input by writting [n], 10 being the default value) and to be an accurate and complexe representation of the given input. Each node is indexed by a number to reduce the size of the output, should not include any styling, and with layout=neato, overlap=false, node [shape=rectangle] as parameters. The code should be valid, bugless and returned on a single line, without any explanation. Provide a clear and organized diagram, the relationships between the nodes have to make sense for an expert of that input. Respond in Chinese. My first diagram is: '图表要求'
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`data-analysis` / 流程图与架构图表 · 正文语言：`en`
- 收录来源：[rockbenben/ChatGPT-Shortcut](https://github.com/rockbenben/ChatGPT-Shortcut) · 开源协议：`MIT`
