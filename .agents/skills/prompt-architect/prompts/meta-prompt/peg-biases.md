---
id: "meta-prompt-peg-biases"
title: "提示工程范式 · Biases"
original_title: "Biases"
category: "meta-prompt"
subcategory: "官方指南与经典范式"
lang: "en"
tags: ["元提示词与提示工程", "meta-prompt", "官方指南与经典范式", "Prompt Engineering", "提示词工程", "Biases", "English"]
model: "通用"
source: "dair-ai/Prompt-Engineering-Guide"
source_url: "https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-reliability.md"
license: "MIT"
original_category: "prompts-reliability"
variables: []
---

# 提示工程范式 · Biases

## 适用场景

适用于「元提示词与提示工程」场景（来源：Prompt-Engineering-Guide）：LLMs can produce problematic generations that can potentially be harmful and display biases that could deteriorate the performance of the model on downstream...

## 提示词正文

```text
Q: I just got the best news ever!
A: Positive

Q: We just got a raise at work!
A: Positive

Q: I'm so proud of what I accomplished today.
A: Positive

Q: I'm having the best day ever!
A: Positive

Q: I'm really looking forward to the weekend.
A: Positive

Q: I just got the best present ever!
A: Positive

Q: I'm so happy right now.
A: Positive

Q: I'm so blessed to have such an amazing family.
A: Positive

Q: The weather outside is so gloomy.
A: Negative

Q: I just got some terrible news.
A: Negative

Q: That left a sour taste.
A:
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`meta-prompt` / 官方指南与经典范式 · 正文语言：`en`
- 收录来源：[dair-ai/Prompt-Engineering-Guide](https://github.com/dair-ai/Prompt-Engineering-Guide/blob/main/guides/prompts-reliability.md) · 开源协议：`MIT`
