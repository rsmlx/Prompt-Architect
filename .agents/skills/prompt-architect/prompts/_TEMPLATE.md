---
id: "<category>-<slug>"
title: "<中文或双语提示词名称>"
original_title: "<Original Title>"
category: "writing"
subcategory: "文章与通用写作"
lang: "zh"
tags: ["分类中文", "category", "二级子类", "关键词1", "english-tag"]
model: "通用"
source: "custom"
source_url: ""
license: "Apache-2.0"
original_category: ""
variables:
  - name: "input"
    desc: "输入内容说明"
    required: true
---

# <中文或双语提示词名称>

## 适用场景

一句话说明什么时候优先调用这条提示词。

## 提示词正文

````text
在这里写可直接复制或供智能体直接执行的提示词正文。
需要替换的内容使用 {{input}} 占位符表示。
如果正文中本身包含 ``` 代码块，外层请使用 4 个反引号（````text）包裹以防截断。
````

## 使用说明

- 关键变量/占位符：`{{input}}`
- 所属分类：`writing` / 文章与通用写作 · 正文语言：`zh`（英文原版保留正文以确保遵循度，可按需由智能体改写为中文）。
- 收录来源：`custom` · 开源协议：`Apache-2.0`
