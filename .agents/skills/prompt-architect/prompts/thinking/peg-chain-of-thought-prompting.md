---
id: "thinking-peg-chain-of-thought-prompting"
title: "提示工程范式 · Chain-of-Thought Prompting"
original_title: "Chain-of-Thought Prompting"
category: "thinking"
subcategory: "战略规划与深度决策"
lang: "en"
tags: ["深度思考与决策分析", "thinking", "战略规划与深度决策", "Prompt Engineering", "提示词工程", "Chain-of-Thought Prompting", "English"]
model: "通用"
source: "dair-ai/Prompt-Engineering-Guide"
source_url: "https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-advanced-usage.md"
license: "MIT"
original_category: "prompts-advanced-usage"
variables: []
---

# 提示工程范式 · Chain-of-Thought Prompting

## 适用场景

适用于「深度思考与决策分析」场景（来源：Prompt-Engineering-Guide）：Introduced in Wei et al. (2022), chain-of-thought (CoT) prompting enables complex reasoning capabilities through intermediate reasoning steps. You can combin...

## 提示词正文

```text
The odd numbers in this group add up to an even number: 4, 8, 9, 15, 12, 2, 1.
A: Adding all the odd numbers (9, 15, 1) gives 25. The answer is False.

The odd numbers in this group add up to an even number: 17,  10, 19, 4, 8, 12, 24.
A: Adding all the odd numbers (17, 19) gives 36. The answer is True.

The odd numbers in this group add up to an even number: 16,  11, 14, 4, 8, 13, 24.
A: Adding all the odd numbers (11, 13) gives 24. The answer is True.

The odd numbers in this group add up to an even number: 17,  9, 10, 12, 13, 4, 2.
A: Adding all the odd numbers (17, 9, 13) gives 39. The answer is False.

The odd numbers in this group add up to an even number: 15, 32, 5, 13, 82, 7, 1. 
A:
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`thinking` / 战略规划与深度决策 · 正文语言：`en`
- 收录来源：[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-advanced-usage.md) · 开源协议：`MIT`
