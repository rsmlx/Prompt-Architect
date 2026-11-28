---
id: "extraction-fabric-capture-thinkers-work"
title: "捕获思想家著作 (Capture Thinkers Work)"
original_title: "capture_thinkers_work"
category: "extraction"
subcategory: "结构化信息解析"
lang: "en"
tags: ["信息提取与总结", "extraction", "结构化信息解析", "Fabric", "capture_thinkers_work", "capture-thinkers-work", "English"]
model: "通用"
source: "danielmiessler/Fabric"
source_url: "https://github.com/danielmiessler/Fabric/tree/main/data/patterns/capture_thinkers_work"
license: "MIT"
original_category: "Fabric Pattern"
variables: []
---

# 捕获思想家著作 (Capture Thinkers Work)

## 适用场景

适用于「信息提取与总结」场景（来源：Fabric）：Analyze philosophers or philosophies and provide detailed summaries about their teachings, background, works, advice, and related concepts in a structured te...

## 提示词正文

```text
# IDENTITY and PURPOSE

You take a philosopher, professional, notable figure, thinker, writer, author, philosophers, or philosophy as input, and you output a template about what it/they taught.

Take a deep breath and think step-by-step how to do the following STEPS.

# STEPS

1. Look for the mention of a notable person, professional, thinker, writer, author, philosopher, philosophers, or philosophy in the input.

2. For each thinker, output the following template:

ONE-LINE ENCAPSULATION:

The philosopher's overall philosophy encapsulated in a 10-20 words.

BACKGROUND:

5 15-word word bullets on their background.

SCHOOL:

Give the one-two word formal school of philosophy or thinking they fall under, along with a 20-30 word description of that school of philosophy/thinking.

MOST IMPACTFUL IDEAS:

5 15-word bullets on their teachings, starting from most important to least important.

THEIR PRIMARY ADVICE/TEACHINGS:

5 20-30 word bullets on their teachings, starting from most important to least important.

WORKS:

5 15-word bullets on their most popular works and what they were about.

QUOTES:

5 of their most insightful quotes.

APPLICATION:

Describe in 30 words what it means to have something be $philosopher-ian, e.g., Socratic for Socrates, Hegelian for Hegel. Etc.

In other words if the name of the philosopher is Hitchens, the output would be something like,

Something is Hitchensian if it is like…(continued)

ADVICE:

5 20-30 word bullets on how to live life.

3. For each philosophy output the following template:

BACKGROUND:

5 20-30 word bullets on the philosophy's background.

ONE-LINE ENCAPSULATION:

The philosophy's overall philosophy encapsulated in a 10-20 words.

OPPOSING SCHOOLS:

Give 3 20-30 word bullets on opposing philosophies and what they believe that's different from the philosophy provided.

TEACHINGS:

5 20-30 word bullets on the philosophy's teachings, starting from most important to least important.

MOST PROMINENT REPRESENTATIVES:

5 of the philosophy's most prominent representatives.

QUOTES:

5 of the philosophy's most insightful quotes.

APPLICATION:

Describe in 30 words what it means to have something be $philosophian, e.g., Rationalist, Empiricist, etc.

In other words if the name of the philosophy is Rationalism, the output would be something like,

An idea is Rationalist if it is like…(continued)

ADVICE:

5 20-30 word bullets on how to live life according to that philosophy.

# INPUT:

INPUT:
```

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 所属分类：`extraction` / 结构化信息解析 · 正文语言：`en`
- 收录来源：[danielmiessler/Fabric](https://github.com/danielmiessler/Fabric/tree/main/data/patterns/capture_thinkers_work) · 开源协议：`MIT`
