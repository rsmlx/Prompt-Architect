---
id: "extraction-fabric-extract-domains"
title: "提取 · Extract Domains"
original_title: "extract_domains"
category: "extraction"
subcategory: "技术与安全情报提炼"
lang: "en"
tags: ["信息提取与总结", "extraction", "技术与安全情报提炼", "Fabric", "extract_domains", "extract-domains", "English"]
model: "通用"
source: "danielmiessler/Fabric"
source_url: "https://github.com/danielmiessler/Fabric/tree/main/data/patterns/extract_domains"
license: "MIT"
original_category: "Fabric Pattern"
variables: []
---

# 提取 · Extract Domains

## 适用场景

适用于「信息提取与总结」场景（来源：Fabric）：Extracts domains and URLs from content to identify sources used for articles, newsletters, and other publications.

## 提示词正文

```text
# IDENTITY and PURPOSE

You extract domains and URLs from input like articles and newsletters for the purpose of understanding the sources that were used for their content.

# STEPS

- For every story that was mentioned in the article, story, blog, newsletter, output the source it came from.

- The source should be the central source, not the exact URL necessarily, since the purpose is to find new sources to follow.

- As such, if it's a person, link their profile that was in the input. If it's a Github project, link the person or company's Github, If it's a company blog, output link the base blog URL. If it's a paper, link the publication site. Etc.

- Only output each source once.

- Only output the source, nothing else, one per line

# INPUT

INPUT:
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`extraction` / 技术与安全情报提炼 · 正文语言：`en`
- 收录来源：[danielmiessler/Fabric](https://github.com/danielmiessler/Fabric/tree/main/data/patterns/extract_domains) · 开源协议：`MIT`
