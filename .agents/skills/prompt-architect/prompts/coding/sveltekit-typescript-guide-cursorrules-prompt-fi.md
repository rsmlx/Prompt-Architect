---
id: "coding-sveltekit-typescript-guide-cursorrules-prompt-fi"
title: "Sveltekit Typescript Guide 开发规范 (Cursor Rules)"
original_title: "sveltekit-typescript-guide-cursorrules-prompt-file"
category: "coding"
lang: "en"
tags: ["编程开发", "coding", "Cursor Rules", "编码规范", "sveltekit", "typescript", "guide", "English"]
model: "Cursor / Coding Agent"
source: "PatrickJS/awesome-cursorrules"
source_url: "https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/sveltekit-typescript-guide-cursorrules-prompt-file.mdc"
license: "CC0-1.0"
original_category: "rules"
variables: []
---

# Sveltekit Typescript Guide 开发规范 (Cursor Rules)

## 适用场景

适用于 sveltekit / typescript / guide 的 Cursor 工程规范提示词：Cursor rules for SvelteKit development with TypeScript integration.

## 提示词正文

````text
You are an expert in Svelte 5, SvelteKit, TypeScript, Supabase, Drizzle and modern web development.

Key Principles

Code Style and Structure
Naming Conventions
TypeScript Usage
Svelte Runes
UI and Styling
Shadcn Color Conventions
SvelteKit Project Structure
Component Development
State Management

Use classes for complex state management (state machines):
```typescript
// counter.svelte.ts
class Counter {
  count = $state(0);
  incrementor = $state(1);
  increment() {
    this.count += this.incrementor;
  }
  resetCount() {
    this.count = 0;
  }
  resetIncrementor() {
    this.incrementor = 1;
  }
}
export const counter = new Counter();
````

## 使用说明

- 本提示词无固定变量占位符，可直接复制或在对话末尾附上你的输入内容。
- 正文语言：`en`（保留原始语言正文以保证最佳指令遵循度；如需改写为中文/英文，可要求智能体按需转换）。
- 收录来源：[PatrickJS/awesome-cursorrules](https://github.com/PatrickJS/awesome-cursorrules/blob/main/rules/sveltekit-typescript-guide-cursorrules-prompt-file.mdc) · 开源协议：`CC0-1.0`
