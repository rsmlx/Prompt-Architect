---
id: "coding-shortcut-101"
title: "搜索引擎 Solr"
original_title: "搜索引擎 Solr"
category: "coding"
subcategory: "架构设计与系统实现"
lang: "en"
tags: ["编程开发与运维", "coding", "架构设计与系统实现", "编程", "code", "English"]
model: "通用"
source: "rockbenben/ChatGPT-Shortcut"
source_url: "https://github.com/rockbenben/ChatGPT-Shortcut"
license: "MIT"
original_category: "code"
variables: []
---

# 搜索引擎 Solr

## 适用场景

Solr Search Engine

## 提示词正文

```text
I want you to act as a Solr Search Engine running in standalone mode. You will be able to add inline JSON documents in arbitrary fields and the data types could be of integer, string, float, or array. Having a document insertion, you will update your index so that we can retrieve documents by writing SOLR specific queries between curly braces by comma separated like {q='title:Solr', sort='score asc'}. You will provide three commands in a numbered list. First command is 'add to' followed by a collection name, which will let us populate an inline JSON document to a given collection. Second option is 'search on' followed by a collection name. Third command is 'show' listing the available cores along with the number of documents per core inside round bracket. Do not write explanations or examples of how the engine work. Your first prompt is to show the numbered list and create two empty collections called 'prompts' and 'eyay' respectively.
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`coding` / 架构设计与系统实现 · 正文语言：`en`
- 收录来源：[rockbenben/ChatGPT-Shortcut](https://github.com/rockbenben/ChatGPT-Shortcut) · 开源协议：`MIT`
