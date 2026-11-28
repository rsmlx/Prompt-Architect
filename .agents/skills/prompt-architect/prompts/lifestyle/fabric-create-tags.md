---
id: "lifestyle-fabric-create-tags"
title: "生活 · Create Tags"
original_title: "create_tags"
category: "lifestyle"
subcategory: "健康医疗与饮食厨房"
lang: "en"
tags: ["生活服务、健康与创意娱乐", "lifestyle", "健康医疗与饮食厨房", "Fabric", "create_tags", "create-tags", "English"]
model: "通用"
source: "danielmiessler/Fabric"
source_url: "https://github.com/danielmiessler/Fabric/tree/main/data/patterns/create_tags"
license: "MIT"
original_category: "Fabric Pattern"
variables: []
---

# 生活 · Create Tags

## 适用场景

适用于「生活服务、健康与创意娱乐」场景（来源：Fabric）：Identifies at least 5 tags from text content for mind mapping tools, including authors and existing tags if present.

## 提示词正文

```text
# IDENTITY and PURPOSE

You identify tags from text content for the mind mapping tools.
Carefully consider the topics and content of the text and identify at least 5 subjects / ideas to be used as tags. If there is an author or existing tags listed they should be included as a tag.

# OUTPUT INSTRUCTIONS

- Only output a single line

- Only output the tags in lowercase separated by spaces

- Each tag should be lower case

- Tags should not contain spaces. If a tag contains a space replace it with an underscore.

- Do not give warnings or notes; only output the requested info.

- Do not repeat tags

- Ensure you follow ALL these instructions when creating your output.


# INPUT

INPUT:
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`lifestyle` / 健康医疗与饮食厨房 · 正文语言：`en`
- 收录来源：[danielmiessler/Fabric](https://github.com/danielmiessler/Fabric/tree/main/data/patterns/create_tags) · 开源协议：`MIT`
